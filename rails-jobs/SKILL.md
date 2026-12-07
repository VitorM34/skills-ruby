---
name: rails-jobs
description: Criar, configurar e revisar jobs em segundo plano em Ruby on Rails com Active Job — arquitetura do job, argumentos, retry e discard, idempotência, transações, filas, jobs longos e recorrentes, Solid Queue (padrão do Rails 8) e Sidekiq (Redis), deploy e operação. Use sempre que a tarefa criar ou alterar um job, escolher ou configurar o backend de filas, ou tratar falhas e retries.
---

# Jobs em Ruby on Rails

Cada recomendação traz o trecho original e a fonte. O que não está em documentação está marcado.

| Marca | Fonte |
|---|---|
| `[Rails]` | Rails Guides (`active_job_basics`, `error_reporting`, `configuring`) e API `ActiveJob::Exceptions`, versão 8.1.4.1 |
| `[Solid Queue]` | README do `solid_queue`, tag v1.7.2 |
| `[Sidekiq]` | README (tag v8.1.8) e wiki do Sidekiq |
| `[GitLab]` | Guia de desenvolvimento de Sidekiq do GitLab |
| `[Style]` | Ruby Style Guide |
| `[Gerador]` | O que o `rails new` gera |
| `[Testado]` | Rodado num app Rails 8.1.4.1 descartável, com `solid_queue` 1.7.2, `sidekiq` 8.1.8 e Redis 8.6.1 |

Fronteiras: regra de negócio fica em services (`rails-services`); o servidor Redis, em `rails-redis`; a imagem Docker, em `rails-docker`. Testes de job terão skill própria.

## Antes de mexer

1. Veja o que o projeto já usa: `config.active_job.queue_adapter` (em `config/application.rb` e `config/environments/*.rb`), `Gemfile.lock` (`solid_queue`, `sidekiq`, `good_job`, outro), `config/queue.yml`, `config/recurring.yml`, `config/sidekiq.yml`, `app/jobs/application_job.rb`, e o processo que roda os jobs no deploy (`bin/jobs`, `Procfile`, `config/deploy.yml`, `compose.yaml`).
2. Se o backend não estiver definido, ou se a tarefa pedir para trocá-lo, pergunte. Não troque Solid Queue por Sidekiq (nem o contrário) sem o usuário decidir.
3. Siga as convenções do projeto: nomes de fila, classe base, política de retry.

## Arquitetura: o job é uma casca

O job só carrega os registros, chama um service e registra dados do próprio job. A regra de negócio fica no service.

> "Keep business logic out of workers. A worker loads records from the job arguments, calls a service, and adds job-specific data to the job log."

(`[GitLab]`, o mesmo guia em que a skill `rails-services` se baseia.) Os jobs ficam em `app/jobs`, herdam de `ApplicationJob`, e o gerador cria o arquivo e o teste:

> "Active Job provides a Rails generator to create jobs. The following will create a job in the app/jobs directory (with tests under test/jobs):"

```bash
bin/rails generate job guests_cleanup
```

O método do job segue o mesmo limite de tamanho dos outros:

> "Avoid methods longer than 10 LOC (lines of code)."

(`[Style]`.) Exemplo `[Testado]` (Solid Queue 1.7.2, Rails 8.1.4.1). O service tem a regra e é idempotente; o job só orquestra:

```ruby
# app/services/orders/send_receipt_service.rb
module Orders
  class SendReceiptService
    def initialize(order)
      @order = order
    end

    def execute
      return if order.receipt_sent_at?

      OrderMailer.receipt(order).deliver_now
      order.update!(receipt_sent_at: Time.current)
    end

    private
      attr_reader :order
  end
end
```

```ruby
# app/jobs/orders/send_receipt_job.rb
module Orders
  class SendReceiptJob < ApplicationJob
    queue_as :default

    retry_on Net::OpenTimeout, wait: :polynomially_longer, attempts: 5
    discard_on ActiveJob::DeserializationError

    def perform(order)
      Orders::SendReceiptService.new(order).execute
    end
  end
end
```

```ruby
Orders::SendReceiptJob.perform_later(order)
```

`[Testado]` Executar o job duas vezes enviou um e-mail só; com o registro apagado antes da execução, o job foi descartado sem virar falha.

### Como chamar

> "Both perform_later and perform_now call perform under the hood."

> "In the examples below, the methods can be called from anywhere in your Rails application, most commonly from controllers, models, or other jobs."

```ruby
GuestsCleanupJob.perform_now(guest)            # executa agora, sem fila
GuestsCleanupJob.perform_later(guest)          # enfileira
GuestsCleanupJob.set(wait: 1.week).perform_later(guest)
GuestsCleanupJob.set(wait_until: Date.tomorrow.noon).perform_later(guest)
```

Um job que enfileira dentro de uma transação precisa de cuidado extra: veja "Transações".

## Argumentos

### Tipos aceitos e GlobalID

> "Active Job supports GlobalID for arguments. This makes it possible to pass live Active Record objects to your job instead of class/id pairs, which you then have to manually deserialize."

Tipos aceitos por padrão `[Rails]`: `nil`, `String`, `Integer`, `Float`, `BigDecimal`, `true`, `false`, `Symbol`, `Date`, `Time`, `DateTime`, `ActiveSupport::TimeWithZone`, `ActiveSupport::Duration`, `Hash` (chaves `String` ou `Symbol`), `ActiveSupport::HashWithIndifferentAccess`, `Array`, `Range`, `Module`, `Class`. Outros tipos exigem um serializer próprio:

```ruby
# config/initializers/custom_serializers.rb
Rails.application.config.active_job.custom_serializers << MoneySerializer
```

> "Custom Active Job serializers are registered during application initialization and are expected to remain stable for the lifetime of the process."

Por isso o serializer fica em `autoload_once_paths`:

```ruby
# config/application.rb
config.autoload_once_paths << "#{root}/app/serializers"
```

### O que passar

Passe o registro (GlobalID) ou o id, não o estado:

> "Don't save state to Sidekiq, save simple identifiers."

(`[Sidekiq]`. Com Active Job o registro vira GlobalID sozinho; no `Sidekiq::Job` nativo os argumentos têm de ser tipos simples de JSON.) Mantenha os argumentos pequenos e simples.

### Registro apagado antes da execução

> "If a passed record is deleted after the job is enqueued but before the #perform method is called Active Job will raise an ActiveJob::DeserializationError exception."

O `ApplicationJob` gerado pelo Rails já traz a saída, comentada `[Gerador]`:

```ruby
class ApplicationJob < ActiveJob::Base
  # Automatically retry jobs that encountered a deadlock
  # retry_on ActiveRecord::Deadlocked

  # Most jobs are safe to ignore if the underlying records are no longer available
  # discard_on ActiveJob::DeserializationError
end
```

`discard_on` serve exatamente a esse caso:

> "This is useful when the subject of the job, like an Active Record, is no longer available, and the job is thus no longer relevant."

Descomente as duas linhas se o projeto quiser esse comportamento para todos os jobs. `[Testado]` o job com registro apagado foi descartado e não gerou execução falha.

O `[GitLab]` dá o motivo geral para proteger o job contra estado que mudou:

> "This means that a lot can happen in between the job being scheduled and its execution. Therefore, we must guard workers so they don't fail 25 times when the state changes after they are scheduled."

### Mudar os argumentos de um job

Jobs já enfileirados continuam na fila durante um deploy.

> "Jobs need to be backward and forward compatible between consecutive versions of the application. Adding or removing an argument may cause problems."

`[GitLab]` Para adicionar um argumento: primeiro o job aceita o argumento com valor padrão; depois os chamadores passam a enviá-lo; por último o padrão sai. Para remover: primeiro o job passa a ignorá-lo (com padrão `nil`), depois os chamadores param de enviá-lo, e só então ele sai do `perform`. Cada passo vai num deploy separado.

## Idempotência

O backend pode executar o mesmo job mais de uma vez:

> "Just remember that Sidekiq will execute your job at least once, not exactly once."

`[GitLab]` define o que é idempotente:

> "It can safely run multiple times with the same arguments."

No exemplo acima o service verifica `receipt_sent_at?` antes de agir, então uma reexecução não reenvia o e-mail. `[Sidekiq]` cita transação de banco ou código resiliente como as duas formas de lidar com execução parcial. No Solid Queue, o README só sugere uma política própria de recuperação (jobs mortos por queda do processo) a quem sabe que os jobs são idempotentes (seção "Falhas no Solid Queue").

## Falhas: retry, discard e rescue

### O que o Rails faz por padrão

> "A failed job will not be retried, unless configured otherwise."

> "If an exception from a job is not rescued, then the job is referred to as "failed"."

Cada backend trata o job falho do seu jeito (veja as seções de cada um).

### `retry_on` e `discard_on`

Assinaturas e padrões `[Rails]` (API):

```ruby
retry_on(*exceptions, wait: 3.seconds, attempts: 5, queue: nil, priority: nil, jitter: JITTER_DEFAULT, report: false)
discard_on(*exceptions, report: false)
```

> ":attempts - Enqueues the job the specified number of times (default: 5 attempts) or a symbol reference of :unlimited to retry the job until it succeeds. The number of attempts includes the original job execution."

> ":wait - Re-enqueues the job with a delay specified either in seconds (default: 3 seconds), as a computing proc that takes the number of executions so far as an argument, or as a symbol reference of :polynomially_longer"

O jitter padrão é 0,15 com `load_defaults` 6.1 ou mais (`config.active_job.retry_jitter`). Exemplos da API:

```ruby
class RemoteServiceJob < ActiveJob::Base
  retry_on CustomAppException # defaults to ~3s wait, 5 attempts
  retry_on AnotherCustomAppException, wait: ->(executions) { executions * 2 }
  retry_on CustomInfrastructureException, wait: 5.minutes, attempts: :unlimited
  retry_on ActiveRecord::Deadlocked, wait: 5.seconds, attempts: 3
  retry_on Net::OpenTimeout, Timeout::Error, wait: :polynomially_longer, attempts: 10
  retry_on YetAnotherCustomAppException, report: true
end
```

Quando as tentativas acabam:

> "If the exception keeps getting raised beyond the specified number of attempts, the exception is allowed to bubble up to the underlying queuing system, which may have its own retry mechanism or place it in a holding queue for inspection."

> "retry_on and discard_on handlers are searched from bottom to top, and up the class hierarchy. The handler of the first class for which exception.is_a?(klass) holds true is the one invoked, if any."

Para agir depois do descarte há `after_discard` (o job é descartado por exceção não tratada) e o bloco de `retry_on`/`discard_on`:

```ruby
class GuestsCleanupJob < ApplicationJob
  after_discard { |job, exception| Rails.logger.error "#{job.class.name} discarded: #{exception.message}" }
end
```

`[Testado]` Com `retry_on RuntimeError, wait: 1.second, attempts: 3` o job rodou 3 vezes no Solid Queue, com intervalo de cerca de 2 segundos (1 de espera mais o ciclo de polling).

### Quais erros reter, quais descartar

`[Sidekiq]` Para o que é esperado, use a lógica da aplicação, não retry:

> "Sidekiq retries are for unexpected errors: bugs, 3rd party service downtime, etc. If you have a system which needs a business process to handle expected errors, that's not appropriate for retries."

Quando o número de tentativas deve ser baixo, `[GitLab]`:

- o job chama um serviço externo sem garantia de entrega (webhooks);
- o job não é idempotente e rodar de novo deixa o sistema inconsistente;
- é um cron frequente e não precisa de duas execuções do mesmo job.

E o guia manda deixar a exceção subir:

> "You should allow exceptions to be raised so that Sidekiq can reschedule the job."

### Reportar erros

O Rails já envolve os jobs no *error reporter*:

> "Rails wraps all executions (such as HTTP requests, jobs, and rails runner invocations) in the error reporter, so any unhandled errors raised in your app will automatically be reported to your error-reporting service via their subscribers."

`[Testado]` Um job sem tratamento que falhou no Solid Queue foi reportado sozinho (`handled=false`, `source: "application.solid_queue"`).

Só se o serviço de erros não capturar os erros dos jobs, o Solid Queue e o guia do Rails mostram este gancho:

```ruby
class ApplicationJob < ActiveJob::Base
  rescue_from(Exception) do |exception|
    Rails.error.report(exception)
    raise exception
  end
end
```

`[Testado]` Com esse gancho o erro foi reportado uma vez só (`handled=true`, `source: "application"`), sem reporte duplicado. O guia de erros documenta o valor:

> "handled: a Boolean to indicate if the error was handled. This is set to true by default."

E-mails passam por outra classe, que herda de `ActiveJob::Base`, não de `ApplicationJob`:

```ruby
class ApplicationMailer < ActionMailer::Base
  ActionMailer::MailDeliveryJob.rescue_from(Exception) do |exception|
    Rails.error.report(exception)
    raise exception
  end
end
```

> "Under the hood, deliver_later works by enqueuing an ActionMailer::MailDeliveryJob — a built-in Active Job job that Rails provides"

## Transações e enqueue

O problema: o job pode rodar antes do commit, ou ser enfileirado mesmo com rollback.

> "In that case, the job may run before the data it needs is visible to other connections, or it may be enqueued even if the transaction rolls back."

Três saídas `[Rails]`:

1. Ligar `enqueue_after_transaction_commit`, que adia o enqueue até o commit:

   ```ruby
   class ApplicationJob < ActiveJob::Base
     self.enqueue_after_transaction_commit = true
   end
   ```

   > "If you're unsure whether your code relies on transactional integrity, enabling enqueue_after_transaction_commit globally in ApplicationJob is the safest default."

2. Enfileirar a partir de `after_commit`:

   ```ruby
   after_commit :schedule_cleanup, on: :create

   def schedule_cleanup
     GuestsCleanupJob.perform_later(self)
   end
   ```

3. Com Solid Queue no mesmo banco do app, o enqueue participa da transação (`[Testado]` com banco único: após rollback, 0 jobs enfileirados, mesmo sem `enqueue_after_transaction_commit`), mas o guia desaconselha depender disso:

   > "However, Rails 8 configures Solid Queue on a separate database by default, precisely to avoid implicit coupling to this behavior."

`[Sidekiq]` tem o equivalente próprio, que vai no initializer do Sidekiq:

```ruby
Sidekiq.transactional_push!
```

> "Transactional push doesn't support push_bulk to prevent potential excessive memory utilization."

`[Testado]` (os dois backends): o padrão de `enqueue_after_transaction_commit` é `false`; um job enfileirado dentro de uma transação com rollback **foi enfileirado** mesmo assim (no Solid Queue, com o banco de filas separado; no Sidekiq, no Redis), enquanto o job com `enqueue_after_transaction_commit = true` não foi.

## Filas e prioridade

```ruby
class GuestsCleanupJob < ApplicationJob
  queue_as :low_priority
end
```

> "One way to name queues is based on latency. So instead of "critical", "default", or "low", queues could be named "within_30_seconds", "within_5_minutes", and "within_1_hour"."

- `config.active_job.default_queue_name` muda a fila padrão (`"default"`).
- `config.active_job.queue_name_prefix` e `queue_name_delimiter` prefixam o nome da fila. O guia do Rails dá o exemplo `Rails.env`. `[Sidekiq]` avisa que isso não isola ambientes:

  > "Don't use environment-specific prefixes. Each environment should use a separate Redis database altogether"

  As duas fontes não se contradizem: o prefixo só isola o **nome da fila**. `[Testado]` com dois "ambientes" (staging e production) num Redis compartilhado:

  | Cenário | Resultado |
  |---|---|
  | Sem prefixo | O processo de **production executou** os jobs criados no **staging** (imediato e agendado) |
  | Prefixos `staging_` e `production_` | Production não executou nada do staging, mas o agendador de production **moveu** o job agendado do staging do conjunto compartilhado para a fila `staging_default` |
  | Banco 1 do Redis para staging e banco 0 para production | Production não executou nada e os dados do staging ficaram intactos |

  Regra: **um Redis (ou um banco do Redis) por ambiente**. O prefixo, se usado, é só organização de filas; com ele, o `sidekiq.yml` e o `queue.yml` listam os nomes já prefixados.
- Com prefixo, o backend novo tem de escutar os nomes prefixados:
  > "If you use config.active_job.queue_name_prefix, make sure your new backend's worker configuration listens to the prefixed queue names, not the bare names."

Prioridade numérica:

```ruby
class GuestsCleanupJob < ApplicationJob
  queue_with_priority 10
end
```

> "If a lower priority number performs before or after a higher priority number depends on the adapter implementation."

No Solid Queue o menor número é prioridade maior, e a ordem das filas manda sobre a prioridade:

> "We recommend not mixing queue order with priorities but either choosing one or the other, as that will make job execution order more straightforward for you."

## Jobs longos e em lote

### Enfileirar muitos jobs de uma vez

```ruby
cleanup_jobs = Guest.all.map { |guest| GuestsCleanupJob.new(guest) }
ActiveJob.perform_all_later(cleanup_jobs)
```

> "Bulk enqueuing reduces the number of round trips to the queue data store (such as Redis or a database), making it a more performant operation than enqueuing the same jobs individually."

Retorna `nil`. Os callbacks `around_enqueue` não rodam em cada job, e `limits_concurrency` do Solid Queue não é compatível com o enqueue em lote. `[Testado]` nos dois backends: retorno `nil` e todos os jobs enfileirados.

### Jobs que podem ser interrompidos (Continuations)

> "Active Job Continuations allow jobs to be split into resumable steps, so that long-running jobs can make progress after interruptions."

> "Code that is not part of a step will be executed on each job run. If a job is interrupted, previously completed steps will be skipped."

O exemplo do guia, com cursor, **falha como está escrito** no Rails 8.1.4.1:

```ruby
step :process do |step|
  @import.records.find_each(start: step.cursor) do |record|
    record.process
    step.advance!          # => ActiveJob::Continuation::UnadvanceableCursorError
  end
end
```

`[Testado]` `advance!` chama `succ` no cursor e o cursor começa `nil`, então a primeira chamada levanta `Cursor class 'NilClass' does not implement 'succ'`. A forma que funciona informa o valor de partida:

```ruby
class ProcessImportJob < ApplicationJob
  include ActiveJob::Continuable

  def perform(import_id)
    @import = Import.find(import_id)

    step :process do |step|
      @import.records.find_each(start: step.cursor) do |record|
        record.process
        step.advance! from: record.id
      end
    end
  end
end
```

`[Testado]` Esse formato rodou e percorreu os registros.

**Retomada após interrupção real** `[Testado]` com um job de 3 passos (`prepare`, `process` com cursor, `finish`):

| Backend | O que aconteceu |
|---|---|
| Solid Queue | `TERM` no `bin/jobs` com o job no item 10: o job foi reagendado; ao reiniciar, rodou com `executions=2`, **não repetiu** `prepare`, retomou no item 11 e terminou em `finish`, sem item duplicado |
| Sidekiq (adapter do Sidekiq, `stopping?` implementado) | `TERM` com timeout de 15 s e job de ~50 s: o processo encerrou em **1 s** (parou no checkpoint), o job foi para o `ScheduledSet` e, depois de reiniciar, retomou com `executions=2`, sem repetir `prepare` nem itens |

Cuidado: com `advance! from: i`, a interrupção no meio de um item pode reexecutar aquele item. Escreva o corpo do passo de forma idempotente.

No Sidekiq, o job retomado volta pelo agendador, que é aproximado (veja "Jobs recorrentes"), então a retomada pode demorar alguns segundos depois de o processo subir.

No `Sidekiq::Job` nativo, para jobs mais longos que o timeout de desligamento, `[Sidekiq]`:

> "Long running jobs (jobs running longer than the default 25 second timeout) can lead to job loss or duplicate execution."

```ruby
big_list_of_items.find_each do |item|
  process(item)
  raise Sidekiq::Shutdown if interrupted?
end
```

## Jobs recorrentes

`[Solid Queue]` Em `config/recurring.yml`, com a agenda lida pelo Fugit:

```yaml
production:
  a_periodic_job:
    class: MyJob
    args: [ 42, { status: "custom_status" } ]
    schedule: every second
  a_cleanup_task:
    command: "DeletedStuff.clear_all"
    schedule: every day at 9am
```

`[Gerador]` O arquivo gerado só tem, em `production`, a limpeza de jobs terminados (`SolidQueue::Job.clear_finished_in_batches`, de hora em hora). Para pular o scheduler em staging ou review apps: `SOLID_QUEUE_SKIP_RECURRING=true`.

`[Testado]` Com uma seção `development` contendo uma tarefa `class:` a cada 2 s e uma tarefa `command:` a cada 3 s, em ~11 s o job rodou 5 vezes e o `command` 3; o `command` roda como `SolidQueue::RecurringJob` na fila `solid_queue_recurring`. Com `SOLID_QUEUE_SKIP_RECURRING=true`, nenhuma das duas rodou. Cada ambiente precisa da sua própria seção no arquivo.

No Sidekiq, os jobs periódicos são recurso da versão Enterprise; a documentação aponta gems de terceiros como alternativa:

> "Other 3rd party gems also offer cron-like functionality."

O agendamento com `wait`/`perform_in` é aproximado:

> "Sidekiq's scheduler is not meant to be second-precise."

## Limitar concorrência

`[Solid Queue]` `limits_concurrency`:

```ruby
class InvoiceExportJob < ApplicationJob
  limits_concurrency to: 1, key: ->(account_id) { "invoice_export_#{account_id}" }, duration: 10.minutes
  def perform(account_id); end
end
```

`[Testado]` Três jobs com a mesma chave e um com outra: 2 ficaram prontos e 2 bloqueados.

> "Concurrency controls introduce significant overhead (blocked executions need to be created and promoted to ready, semaphores need to be created and updated) so you should consider carefully whether you need them."

> "we encourage relying on a limited number of workers per queue instead."

> "We generally advise against mixing concurrency controls with waiting/scheduling in the future."

## Solid Queue (padrão do Rails 8)

`[Rails]`

> "Solid Queue is a database-backed queue backend for Active Job and the default queue backend for Rails version 8.0 onwards."

Em produção já vem ligado `[Gerador]`:

```ruby
# config/environments/production.rb
config.active_job.queue_adapter = :solid_queue
config.solid_queue.connects_to = { database: { writing: :queue } }
```

```yaml
# config/database.yml (produção, SQLite)
production:
  primary:
    <<: *default
    database: storage/production.sqlite3
  queue:
    <<: *default
    database: storage/production_queue.sqlite3
    migrations_paths: db/queue_migrate
```

> "The key queue from the database configuration needs to match the key used in the configuration for config.solid_queue.connects_to"

Depois, `bin/rails db:prepare` cria as tabelas (esquema em `db/queue_schema.rb`) e `bin/jobs start` inicia o supervisor.

- **Banco separado é o recomendado.** Para usar um banco só: copie `db/queue_schema.rb` para uma migration normal, apague o arquivo e retire `config.solid_queue.connects_to` de `production.rb`.
  > "Running Solid Queue in a separate database is recommended, but it's also possible to use one single database for both the app and the queue."
- **Desenvolvimento.** O padrão é o adapter `:async` em memória, sem durabilidade. O guia mostra como ligar o Solid Queue em dev (um banco `queue` no `database.yml` e as duas linhas do adapter em `development.rb`):
  > "With the default async adapter, if the process crashes or the machine is reset, then all outstanding jobs are lost. This can be acceptable for non-critical jobs in development."

  `[Solid Queue]` Em dev, o log do Solid Queue vai para `log/development.log`; para ver no terminal: `config.solid_queue.logger = ActiveSupport::Logger.new(STDOUT)`.
- **Validar a configuração** sem subir processo, útil em CI e deploy:

  ```bash
  bin/jobs check
  ```

  `[Testado]` `Solid Queue configuration is valid.` e saída 0.

### Processos e `queue.yml`

> "Workers poll queues for jobs that are ready to run and execute them. Dispatchers handle scheduled jobs — they check for jobs due to run in the future and move them into the ready queue for workers to pick up. A Supervisor manages both workers and dispatchers, by forking and monitoring them."

`config/queue.yml` gerado `[Gerador]`:

```yaml
default: &default
  dispatchers:
    - polling_interval: 1
      batch_size: 500
  workers:
    - queues: "*"
      threads: 3
      processes: <%= ENV.fetch("JOB_CONCURRENCY", 1) %>
      polling_interval: 1
```

Sem arquivo, o padrão é um dispatcher e um worker; o `polling_interval` padrão do worker é 0,1 s (o arquivo gerado usa 1 s).

- **Threads e pool de conexões** `[Solid Queue]`:
  > "It is recommended to set this value less than or equal to the queue database's connection pool size minus 2, as each worker uses connections for polling and heartbeat and thread mode may use additional connections for job execution."
- **Modo `fork` é o padrão e o recomendado:**
  > "The recommended and default mode is `fork`. Only use `async` if you know what you're doing and have strong reasons to"
- **Filas com nome exato**, não curinga, para o polling ficar rápido:
  > "if you want to ensure optimal performance on polling, the best way to do that is to always specify exact names for them, and not have any queues paused."

  ```yaml
  queues: [ background, backend ]   # em vez de: queues: back*
  ```
- **Ordem das filas é estrita** `[Rails]`: com `queues: [critical, default, low]` nada sai de `default` enquanto `critical` tiver jobs, e uma fila baixa pode passar fome. `[Testado]` com `queues: [critical, default]` e 1 thread: dois jobs em `critical` (prioridades 50 e 99) rodaram **antes** de três em `default` (prioridades 0, 5, 10), e dentro de cada fila o número menor foi primeiro.
- **MySQL/MariaDB:** o README recomenda `READ COMMITTED` no banco de filas para evitar deadlocks por gap locks (`variables: transaction_isolation: READ-COMMITTED` no `database.yml`). Esse item vem só do README: não havia MySQL para testar.

### Falhas no Solid Queue

> "Solid Queue doesn't include any automatic retry mechanism"

> "Failed jobs that aren't configured with retry_on will go straight to failed executions without retrying."

`[Solid Queue]` O job falho fica em `solid_queue_failed_executions` até alguém decidir:

```ruby
failed_execution = SolidQueue::FailedExecution.find(id)
failed_execution.error   # inspecionar
failed_execution.retry   # reenfileirar
failed_execution.discard # apagar
```

`[Testado]` Um job sem `retry_on` que levantou `ArgumentError` foi parar em `failed_executions`, e `retry` o devolveu para a fila de prontos. Para ver e agir por uma interface, o README recomenda o `mission_control-jobs`.

**Processo morto.** Se o worker leva `KILL` (por exemplo, limite de memória do container), os jobs em andamento viram falha com `SolidQueue::Processes::ProcessExitError` ou `ProcessPrunedError`, e **não** são reenfileirados sozinhos:

> "Solid Queue deliberately doesn't retry these automatically: the job itself might be what's killing the process (for example, a job that exhausts the container's memory), and retrying it blindly would just kill the next worker too."

`retry_on` e `rescue_from` não atuam nesses erros. `[Testado]` Com `kill -9` no processo do worker, num job com `retry_on StandardError, attempts: 5`: o job virou `FailedExecution` com `SolidQueue::Processes::ProcessExitError` (`Received unhandled signal 9`), **rodou uma vez só** (sem retry) e o supervisor registrou um worker novo. O README mostra como assinar o evento `fail_many_claimed.solid_queue` para quem sabe que os jobs são idempotentes e quer uma política própria de recuperação (com trava contra loop de retry).

**Desligamento.** `TERM` e `INT` iniciam o desligamento gracioso; o supervisor espera `SolidQueue.shutdown_timeout` (5 s por padrão) antes de mandar `QUIT`. `[Testado]` `TERM` no `bin/jobs` encerrou supervisor, dispatcher e worker de forma limpa (o log mostra `Release claimed jobs` com tamanho 0).

**Jobs terminados** ficam na tabela por 1 dia (`clear_finished_jobs_after`), limpos pela tarefa recorrente que o gerador cria.

### Onde o Solid Queue roda

`[Gerador]` O `config/puma.rb` traz `plugin :solid_queue if ENV["SOLID_QUEUE_IN_PUMA"]`, e o `config/deploy.yml` (Kamal) explica:

> "Run the Solid Queue Supervisor inside the web server's Puma process to do jobs."

> "When you start using multiple servers, you should split out job processing to a dedicated machine."

O mesmo arquivo traz, comentado, um servidor só de jobs (`cmd: bin/jobs`), e `JOB_CONCURRENCY` para o número de processos. `[Solid Queue]` Se o app usa Puma em dev mas não usa Solid Queue em dev, o plugin do Puma não pode ficar ligado:

> "If you're using Puma in development but you don't want to use Solid Queue in development, make sure you avoid the plugin being used"

`[Testado]` Com `SOLID_QUEUE_IN_PUMA=1 bin/rails server`, o Puma subiu supervisor, dispatcher e worker, processou um job enfileirado antes e, no `TERM`, encerrou tudo junto. **Sem** a variável, o Puma sobe e **nenhum processo do Solid Queue existe**: com o adapter `:solid_queue` ligado, os jobs ficam na fila sem rodar. Em produção, confirme que a variável está no deploy (o `deploy.yml` gerado a define) ou que há um processo `bin/jobs`.

## Sidekiq (Redis)

Use quando o projeto escolher Sidekiq. `[Rails]`:

> "Each backend requires its own gem and typically its own process."

> "some (like Sidekiq) require additional infrastructure such as Redis."

Requisitos `[Sidekiq]`:

> "Redis: Redis 7.0+, Valkey 7.2+ or Dragonfly 1.27+"

### Instalação com Active Job

```ruby
# Gemfile
gem "sidekiq"

# config/application.rb
config.active_job.queue_adapter = :sidekiq
```

> "The Active Job adapter must be set to `:sidekiq` or else it will use the default value provided by Rails, which is `:async`."

Redis pela variável de ambiente (`[Sidekiq]` prefere a variável a um initializer):

> "You can set the Redis URL using an environment variable. The easiest option is to set `REDIS_URL`."

Se usar initializer, ele precisa configurar servidor **e** cliente (a página usa uma URL fixa; aqui, `ENV`):

```ruby
Sidekiq.configure_server { |config| config.redis = { url: ENV["REDIS_URL"] } }
Sidekiq.configure_client { |config| config.redis = { url: ENV["REDIS_URL"] } }
```

### Como iniciar o processo

```bash
bundle exec sidekiq -C config/sidekiq.yml
```

Não passe `-r ./config/environment.rb`. `[Testado]` em `development` (4 jobs enfileirados antes de subir o processo, 3 rodadas de cada): sem `-r`, os 4 jobs rodaram nas 3 rodadas; com `-r ./config/environment.rb`, rodaram só 3 de 4 nas 3 rodadas, e o job restante falhou com `uninitialized constant Sidekiq::ActiveJob`. A própria ajuda do Sidekiq descreve `-r` como "Location of Rails application with jobs or file to require"; num app Rails, deixe o Sidekiq carregar a aplicação sozinho.

### Filas e concorrência

> "Sidekiq requires you to define the queues to process when it starts."

```yaml
# config/sidekiq.yml
:concurrency: 5
:queues:
  - critical
  - default
  - low
```

`[Testado]` Um job numa fila **não listada** ficou parado no Redis e não foi processado; com a fila listada, o job rodou (inclusive com argumento `Hash`). Filas na ordem, sem peso, são estritas:

> "This means that any job in the default queue will be processed only when the critical queue is empty."

Concorrência `[Sidekiq]`: cada processo cria 5 threads por padrão, e o pool do Active Record tem de acompanhar:

> "Set `pool` equal to the number of threads"

### Retry: duas camadas

`[Sidekiq]` O Active Job com Sidekiq tem dois mecanismos:

> "The default Active Job retry scheme—when using `retry_on`—is 5 retries, 3 seconds apart. Once this is done (after 15-30 seconds), Active Job will kick the job back to Sidekiq, where Sidekiq's retries with exponential backoff will take over."

E o retry do Sidekiq:

> "It will perform 25 retries over approximately 20 days."

> "After 25 times, Sidekiq will move that job to the Dead Job queue, assuming that it will need manual intervention to work."

`[Testado]` Com `retry_on RuntimeError, wait: 1.second, attempts: 2`, o job rodou 2 vezes pelo Active Job e, esgotadas, o erro subiu e o Sidekiq o colocou no `RetrySet` (`retry_count=1` já agendado de novo). Se o projeto quiser uma camada só, defina uma: ou `retry_on`/`discard_on` do Active Job, ou `sidekiq_options retry: N` (o Sidekiq mantém suporte a `sidekiq_retries_exhausted` e `sidekiq_retry_in` em jobs Active Job a partir da 7.1.3).

Jobs que esgotam todas as tentativas vão para o *Dead set* (`retry: false` no `sidekiq_options` os descarta). Se o processo do Sidekiq cai, os jobs em execução se perdem na versão gratuita:

> "If the Sidekiq process segfaults or crashes the Ruby VM, any jobs that were executing will be lost."

`[Testado]` Com `kill -9` no processo do Sidekiq no meio de um job: fila `default`, `RetrySet` e `DeadSet` ficaram com 0 jobs e nada em execução, ou seja, o job **sumiu**. Então, no Sidekiq gratuito, um job que não pode ser perdido precisa ser reconstruível de fora da fila (o estado no banco permite enfileirar de novo).

### Redis do Sidekiq

Diferente do Redis de cache (`rails-redis`):

> "You should set `maxmemory-policy noeviction` in redis.conf so Redis doesn't drop Sidekiq's data silently."

`[Testado]` Esta é a diferença para o cache (`allkeys-lfu`), medida com `maxmemory 3mb` e 600 jobs de ~8 KB enfileirados:

| `maxmemory-policy` | Enfileirados sem erro | Jobs na fila | Erros |
|---|---|---|---|
| `allkeys-lfu` | 600 | 184 | nenhum, **416 jobs perdidos em silêncio** |
| `noeviction` | 206 | 206 | 394 × `RedisClient::OutOfMemoryError`, **a aplicação fica sabendo** |

Por isso não é uma divergência com a skill de cache: dado de fila precisa de `noeviction`, cache pode perder dado.

> "it's important that Sidekiq be run against a Redis instance that is **not** configured as a cache but as a persistent store."

E sobre cluster:

> "Cluster is NOT appropriate for Sidekiq"

A recomendação do Sidekiq é Sentinel, ou um serviço Redis com failover embutido. O Sidekiq repassa o hash de `config.redis` ao `redis-client` (a página de Redis do Sidekiq remete à documentação dele), e com `sentinels` usa `RedisClient.sentinel`:

```ruby
# config/initializers/sidekiq.rb
sentinel = { name: "mymaster", sentinels: [{ host: "127.0.0.1", port: 26380 }], role: :master }
Sidekiq.configure_server { |config| config.redis = sentinel }
Sidekiq.configure_client { |config| config.redis = sentinel }
```

`[Testado]` com 1 master, 1 réplica e 1 Sentinel reais (`down-after-milliseconds 2000`): o job enfileirado via Sentinel foi para o master e replicou para a réplica. Com `kill -9` no master, durante um Sidekiq rodando e um cliente enfileirando de 1 em 1 s: o Sentinel promoveu a réplica, o cliente teve **3 enfileiramentos seguidos com `RedisClient::CannotConnectError` (cerca de 3 s)** e voltou ao normal sozinho; o servidor do Sidekiq sobreviveu e executou todos os 27 jobs enfileirados com sucesso (mais 2 que já estavam na fila). Consequência de projeto: durante um failover o `perform_later` **levanta erro para quem chamou**. Decida onde isso é tratado (por exemplo, não esconder a falha de enfileiramento, e reenfileirar a partir do estado salvo no banco). Número de Sentinels, quorum e tempos são decisão de infraestrutura; consulte a documentação do Redis Sentinel.

Se o time restringir o usuário do Redis por ACL, `[Sidekiq]` dá este ponto de partida:

```
acl setuser sidekiquser +@all -@admin -@dangerous +info allkeys
```

`[Testado]` Com `acl setuser sidekiquser on >SENHA +@all -@admin -@dangerous +info allkeys` (acrescentei `on` e a senha, que a linha da página não traz), o Sidekiq subiu, enfileirou, agendou, executou e retentou jobs, e o `ACL LOG` ficou vazio. A URL leva as credenciais: `redis://sidekiquser:SENHA@host:6379/0` (senha com caractere especial precisa de `CGI.escape`).

### Deploy e desligamento

> "To safely shut down Sidekiq, you need to send it the TSTP signal as early as possible in your deploy process and the TERM signal as late as possible."

> "Your deploy scripts must give Sidekiq N+5 seconds to shutdown cleanly after the TERM signal."

O timeout do `TERM` é 25 s por padrão (`-t`). `[Testado]` com `-t 5` e um job de 40 s: o log registrou `Terminating 1 busy threads` e `Pushed 1 jobs back to Redis`, e o job voltou para a fila. Já o `kill -9` perde o job (seção "Retry: duas camadas"). Se o orquestrador de containers mata o processo antes do `-t`, o job se perde; ajuste o tempo de parada do container ao `-t` mais 5 s (ver `rails-docker`).

### Active Job ou `Sidekiq::Job` nativo

O guia do Rails e o Sidekiq aceitam os dois. O Sidekiq documenta o custo do Active Job:

> "Active Job adds about 30% overhead versus Sidekiq's native Sidekiq::Job API."

(Benchmark do próprio autor do Sidekiq.) Na dúvida, siga o que o projeto já usa. Com `Sidekiq::Job` nativo valem as regras de argumentos simples de JSON (sem símbolos, `Date`, `Time` nem objetos) e `perform_in`/`perform_at` no lugar de `set(wait:)`. Os recursos do Sidekiq Pro e do Enterprise estão fora desta skill.

## Outros backends

`[Rails]` A lista inclui Resque, GoodJob, Que, Delayed Job e outros, e trocar o backend exige só configuração:

> "Note that switching backends doesn't migrate jobs already sitting in the old queue."

Para migrar aos poucos, defina o adapter por job (`self.queue_adapter = :solid_queue`).

**Escopo desta skill:** Solid Queue (o padrão do Rails) e Sidekiq (o backend em Redis que o guia do Rails e a skill `rails-redis` apontam). Para os demais (Resque, GoodJob, Que, Delayed Job e outros) a skill não afirma nada além do que o Rails documenta: tudo o que é de Active Job (argumentos, `retry_on`, `discard_on`, filas, transações, arquitetura do job) vale para qualquer adapter, e a tabela de recursos por adapter (filas, atraso, prioridade, timeout, retries) está na API `ActiveJob::QueueAdapters`. Se o projeto usa outro backend, leia a documentação dele antes de mexer em retry, desligamento e perda de job, porque são exatamente os pontos que mudam de backend para backend.

## Observabilidade

- **Mission Control – Jobs** (`mission_control-jobs`): interface do Rails para os adapters; mostra falhas, argumentos e permite retry ou descarte.
- `config.active_job.verbose_enqueue_logs` mostra no log de onde o job foi enfileirado (liga em desenvolvimento por padrão).
- `config.active_job.log_arguments` controla se os argumentos aparecem no log (padrão `true`).
- Fila crescendo: o guia sugere nomear filas por latência e fazer o backend avisar quando um job passa tempo demais numa fila.

## Testes

O Rails traz `ActiveJob::TestCase` e `ActiveJob::TestHelper` (`perform_enqueued_jobs`, `assert_enqueued_with`). Os testes de job ficam para a skill de testes, ainda por criar.

## Revisão

Em cada achado, informe arquivo, linha e fonte.

1. O job só carrega registros e chama um service? Há regra de negócio dentro do `perform`?
2. O service é idempotente (reexecução não duplica efeito)?
3. Os argumentos são registros (GlobalID) ou ids simples, e não estado?
4. O registro pode ter sumido? Há `discard_on ActiveJob::DeserializationError` ou `find_by` com saída?
5. Cada erro esperado tem tratamento de negócio; só erro inesperado e transitório usa `retry_on`?
6. O enqueue dentro de transação usa `enqueue_after_transaction_commit` ou `after_commit`?
7. A fila existe na configuração do backend (`queue.yml` ou `sidekiq.yml`) e o nome é exato?
8. Mudou o `perform`? Os jobs já enfileirados continuam compatíveis durante o deploy?
9. Há processo de jobs separado do web no deploy e o tempo de desligamento cobre o job mais longo?
10. Erros de job chegam ao serviço de erros (e o `rescue_from` só existe se ele não captura sozinho)?
11. No Sidekiq, o Redis é persistente com `noeviction` e separado do cache?

## Fontes

- https://guides.rubyonrails.org/active_job_basics.html
- https://guides.rubyonrails.org/error_reporting.html
- https://guides.rubyonrails.org/configuring.html
- https://api.rubyonrails.org/classes/ActiveJob/Exceptions/ClassMethods.html
- https://github.com/rails/solid_queue/blob/v1.7.2/README.md
- https://github.com/sidekiq/sidekiq/blob/v8.1.8/README.md
- https://github.com/sidekiq/sidekiq/wiki/Best-Practices
- https://github.com/sidekiq/sidekiq/wiki/Error-Handling
- https://github.com/sidekiq/sidekiq/wiki/Active-Job
- https://github.com/sidekiq/sidekiq/wiki/Using-Redis
- https://github.com/sidekiq/sidekiq/wiki/Advanced-Options
- https://github.com/sidekiq/sidekiq/wiki/Deployment
- https://github.com/sidekiq/sidekiq/wiki/Scheduled-Jobs
- https://docs.gitlab.com/development/sidekiq/
- https://docs.gitlab.com/development/sidekiq/idempotent_jobs/
- https://docs.gitlab.com/development/sidekiq/compatibility_across_updates/
- https://github.com/rubocop/ruby-style-guide
