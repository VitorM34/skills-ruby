---
name: rails-redis
description: Configurar e usar Redis em projetos Ruby on Rails — cache store (redis_cache_store), adapter do Action Cable, cliente redis / redis-client com connection pool, chaves, TTL, pipeline, segurança (ACL, TLS), eviction, persistência e dev container. Use sempre que a tarefa adicionar, configurar, revisar ou depurar Redis em um app Rails.
---

# Redis em Ruby on Rails

Cada recomendação traz o trecho original e a fonte. O que não está em documentação está marcado.

| Marca | Fonte |
|---|---|
| `[Rails]` | Rails Guides (`caching_with_rails`, `action_cable_overview`, `active_job_basics`) e API `ActiveSupport::Cache::RedisCacheStore`, versão 8.1.4.1 |
| `[redis-rb]` | README do gem `redis`, tag v6.1.1 |
| `[redis-client]` | README do gem `redis-client`, tag v0.31.0 |
| `[connection_pool]` | README do gem `connection_pool`, tag v3.0.3 |
| `[Redis]` | Documentação do Redis em redis.io (segurança, ACL, eviction, persistência, administração, chaves, pipelining) |
| `[Testado]` | Rodado num app Rails 8.1.4.1 descartável, com `redis` 6.1.1 e servidor Redis 8.6.1 |
| `[Gerador]` | O que o `rails new` gera |

Esta skill cobre só Redis. A imagem Docker do app está em `rails-docker`; jobs (Sidekiq) e testes terão skills próprias.

## Antes de mexer

1. Veja o que o projeto já usa: `Gemfile` e `Gemfile.lock` (`redis`, `hiredis-client`, `sidekiq`, `solid_cache`, `solid_queue`, `solid_cable`), `config/environments/*.rb` (`cache_store`), `config/cable.yml`, `config.active_job.queue_adapter`, variáveis `REDIS_URL` no deploy e o `compose.yaml`.
2. Se não ficar claro para que o Redis será usado (cache, Action Cable, jobs, acesso direto) ou se já existe um servidor Redis, pergunte. Não troque Solid Cache, Solid Queue ou Solid Cable por Redis sem o usuário decidir.
3. Siga o que o projeto já faz: nomes de variáveis, quantidade de instâncias, gem de cliente.

## Redis é opcional no Rails 8

O padrão do Rails 8 é banco de dados, não Redis:

> "Solid Cache is a database-backed Active Support cache store. It is the default cache store for new Rails applications."

> "Rather than requiring a separate infrastructure dependency like Redis, Solid Queue uses your existing database to persist and process jobs."

> "The Solid Cable adapter is a database-backed solution that uses Active Record."

Use Redis quando o projeto escolher. As seções abaixo mostram como fazer certo.

## Onde o Rails usa Redis

| Uso | Configuração | Seção |
|---|---|---|
| Cache | `config.cache_store = :redis_cache_store` | Cache store |
| Action Cable | `adapter: redis` em `config/cable.yml` | Action Cable |
| Active Job | adapter de terceiros, como Sidekiq | Jobs |
| Acesso direto | cliente `redis` com pool | Cliente direto |

## Instalação

```ruby
gem "redis", ">= 4.0.1"
```

> "To get started, add the redis gem to your Gemfile:"

- `[Gerador]` Com `rails new --skip-solid` o Gemfile traz a linha comentada `# gem "redis", ">= 4.0.1"` sob o comentário `# Use Redis adapter to run Action Cable in production`, e o `cable.yml` de produção usa o adapter `redis`.
- `[Testado]` `redis` 6.1.1 funciona com Rails 8.1.4.1 no cache store e no Action Cable.
- `[redis-rb]` Versão atual do cliente:
  > "Ruby 3.2 and newer."
  A partir da 6.0 o cliente usa RESP3 por padrão; para manter RESP2: `Redis.new(protocol: 2)`.
- `[redis-rb]` `hiredis-client` é opcional:
  > "It is best to use hiredis when you have large replies"

  ```ruby
  gem "redis"
  gem "hiredis-client"
  ```
- Para uso direto fora do cache store, adicione `gem "connection_pool"` (seção Cliente direto).

## Uma instância para cache, outra para dados

> "Take care to use a dedicated Redis cache rather than pointing this at a persistent Redis server (for example, one used as an Active Job queue)."

> "Redis does not expire keys by default, so you should use a dedicated Redis cache server and avoid filling your persistent Redis instance with volatile cache data."

`[Redis]` Mesma recomendação na página de eviction:

> "you should consider running two separate Redis instances in a case like this, if possible."

Cache em servidor próprio. Quando o servidor for compartilhado com outros usos ou outros apps, use `namespace` no cache e `channel_prefix` no Action Cable. Os nomes das variáveis de ambiente de cada instância são escolha do projeto; os exemplos do Rails usam `REDIS_URL`.

## Cache store

Configuração no `config/environments/*.rb` do ambiente. `[Rails]`:

```ruby
config.cache_store = :redis_cache_store, { url: ENV["REDIS_URL"] }
```

Versão de produção do guia:

```ruby
cache_servers = %w(redis://cache-01:6379/0 redis://cache-02:6379/0)
config.cache_store = :redis_cache_store, { url: cache_servers,
  connect_timeout: 30, # Defaults to 1 second
  read_timeout: 0.2, # Defaults to 1 second
  write_timeout: 0.2, # Defaults to 1 second
  reconnect_attempts: 2, # Defaults to 1
  error_handler: -> (method:, returning:, exception:) {
    # Report errors to Sentry as warnings
    Sentry.capture_exception exception, level: "warning",
      tags: { method: method, returning: returning }
  }
}
```

O guia mostra duas URLs: com um array de URLs o Rails cria `Redis::Distributed` (API). Para um servidor só, use a forma simples acima.

### Opções

| Opção | Comportamento | Fonte |
|---|---|---|
| `url:` | String vira `Redis.new(url: …)`; array vira `Redis::Distributed` | API |
| `pool:` | Envolve o cliente em `ConnectionPool`; `pool: false` desliga | API e guia |
| `namespace:` | Sem namespace por padrão | API |
| `compress:` / `compress_threshold:` | Comprime acima de 1 kB | API |
| `expires_in:` | Sem expiração por padrão | API |
| `race_condition_ttl:` | Desligado por padrão | API |
| `skip_nil: true` | Não guarda `nil` | API |
| `connect_timeout`, `read_timeout`, `write_timeout` | 1 segundo cada | API |
| `reconnect_attempts` | Padrão 1 | guia |
| `error_handler:` | Recebe `method:`, `returning:`, `exception:` | guia e API |

> "No namespace is set by default. Provide one if the Redis cache server is shared with other apps"

> "Compression is enabled by default with a 1kB threshold"

> "No expiry is set on cache entries by default."

> "Race condition TTL is not set by default."

> ":mem_cache_store and :redis_cache_store are configured to use connection pooling."

### Timeouts e falhas

> "Set cache read and write timeouts relatively low. Regenerating a cached value is often faster than waiting more than a second to retrieve it."

> "By default, the cache store will attempt to reconnect to Redis once if the connection fails during a request."

> "Cache reads and writes never raise exceptions; they just return nil instead, behaving as if there was nothing in the cache."

`[Testado]` Com o servidor fora do ar, `read` devolve `nil`, `fetch` executa o bloco e devolve o valor, e o `error_handler` é chamado com `exception` `Redis::CannotConnectError`. O valor de `method:` é `:read_entry` ou `:write_entry` (nome interno do store), não `:read`.

> "Fault tolerant. If the Redis server is unavailable, no exceptions are raised."

Sem `error_handler`, o Rails usa o padrão (log de erro e `ActiveSupport.error_reporter`).

### Exceções à regra de "nunca levanta"

A API marca `clear`, `increment`, `decrement` e `delete_matched` como `Failsafe: Raises errors`. Trate o erro quando usar esses métodos.

### Contadores

> "Incrementing a non-numeric value, or a value written without raw: true, will fail and return nil."

```ruby
cache.write("baz", 5, raw: true)
cache.increment("baz") # => 6
cache.read_counter("baz") # 7
```

### `delete_matched` e `clear`

`delete_matched` aceita só glob do Redis (`h?llo`, `h*llo`, `h[ae]llo`). `[Testado]` Ele usa `SCAN` em lotes e `UNLINK`, não `KEYS`. A API explica:

> "Fetch keys in batches using SCAN to avoid blocking the Redis server."

> "Clear the entire cache on all Redis servers. Safe to use on shared servers if the cache is namespaced."

Sem `namespace`, `clear` executa `FLUSHDB` no banco selecionado.

### Desenvolvimento e teste

> "ActiveSupport::Cache::NullStore does not persist cached values across requests. It is meant for use in development and test environments."

```ruby
config.cache_store = :null_store
```

### Cache local

> "This is especially useful with remote cache stores such as Redis or Memcached, where avoiding repeated network round trips can improve performance."

```ruby
Rails.cache.with_local_cache do
  Rails.cache.read("hot-key")
  Rails.cache.read("hot-key")
end
```

## Servidor Redis usado como cache

> "For a cache-only Redis server, set maxmemory-policy to one of the variants of allkeys. Least-frequently-used eviction (allkeys-lfu) is a good default choice."

`redis.conf` (diretivas da documentação do Redis):

```
maxmemory 100mb
maxmemory-policy allkeys-lfu
```

- **Limite de memória explícito** `[Redis]`:
  > "Set an explicit maxmemory option limit in your instance to make sure that it will report errors instead of failing when the system memory limit is near to be reached."
  Sem limite, o Redis cresce até acabar a memória:
  > "Set maxmemory to zero to specify that you don't want to limit the memory for the dataset. This is the default behavior for 64-bit systems"
- **Réplica ou persistência ligadas** `[Redis]`:
  > "If you are using replication or persistence, we recommend that you set maxmemory to leave a little RAM free to store the buffers."
- **Política de eviction.** O Rails indica `allkeys-lfu` para o cache do Rails. A página de eviction do Redis dá o LRU como padrão geral, para quem não tem motivo para outro:
  > "allkeys-lru is a good default option if you have no reason to prefer any others."

  As duas são recomendações válidas, para contextos diferentes: a do Redis é genérica e a do Rails é específica para o cache do Rails. `[Testado]` Para o cache, o LFU acertou mais nos dois padrões de acesso medidos (cache-aside, `maxmemory 24mb`, valores de 1 KB, 60 mil chaves e 400 mil operações, uma execução com semente fixa):

  | Padrão de acesso | `allkeys-lru` | `allkeys-lfu` |
  |---|---|---|
  | Poucas chaves muito acessadas (Zipf) | 84,6% | 86,0% |
  | Zipf com 30% de leituras de chaves que nunca se repetem | 51,5% | 55,9% |

  Taxa de acerto = `keyspace_hits / (keyspace_hits + keyspace_misses) * 100`. Use `allkeys-lfu` no cache do Rails, como o guia diz. Os números dependem da carga; no seu servidor, meça com essa fórmula antes de trocar. Para fila de jobs, nenhuma das duas serve: veja `noeviction` em `rails-jobs`.
- **Medir** `[Redis]` com `INFO stats`:
  > "keyspace_hits / (keyspace_hits + keyspace_misses) * 100"

  Se a taxa for baixa, olhe `evicted_keys` e `expired_keys`. No Rails, `Rails.cache.stats` devolve o `INFO` do servidor.
- **Políticas `volatile-*`** só quando o mesmo servidor guarda cache e dados persistentes, e a própria documentação prefere dois servidores:
  > "The volatile-lru, volatile-lrm, and volatile-random policies are mainly useful when you want to use a single Redis instance for both caching and for a set of persistent keys."
- **Persistência do servidor de cache.** `[Redis]` lista a opção sem persistência:
  > "No persistence: You can disable persistence completely. This is sometimes used when caching."

  Se o projeto decidir assim, `save ""` e `appendonly no`. `[Testado]` `redis-server --save "" --appendonly no --maxmemory 100mb --maxmemory-policy allkeys-lfu` sobe e mantém essas configurações (`CONFIG GET`). Se houver réplica, leia a seção Operação.

## Action Cable

`config/cable.yml`. `[Rails]`:

```yaml
production:
  adapter: redis
  url: redis://10.10.3.153:6381
  channel_prefix: appname_production
```

`[Gerador]` (`rails new --skip-solid`) o `cable.yml` de produção sai assim (aqui o app se chamava `rtest`):

```yaml
production:
  adapter: redis
  url: <%= ENV.fetch("REDIS_URL") { "redis://localhost:6379/1" } %>
  channel_prefix: rtest_production
```

> "The Redis adapter requires users to provide a URL pointing to the Redis server."

> "a channel_prefix may be provided to avoid channel name collisions when using the same Redis server for multiple applications."

`[Testado]` O prefixo vai para o nome real do canal no Redis: um `broadcast("chat_1", …)` publica em `rtest_production:chat_1`.

> "The async adapter is intended for development/testing and should not be used in production."

> "For every instance of your server you create, and for every worker your server spawns, you will also have a new instance of Action Cable, but the Redis or PostgreSQL adapter keeps messages synced across connections."

TLS:

```yaml
production:
  adapter: redis
  url: rediss://10.10.3.153:tls_port
  channel_prefix: appname_production
  ssl_params:
    ca_file: "/path/to/ca.crt"
```

> "The Redis adapter also supports SSL/TLS connections."

> "It is not recommended to use VERIFY_NONE in production unless you absolutely understand the security implications."

## Jobs (limite desta skill)

`[Rails]` O padrão é Solid Queue. Outros backends exigem o próprio gem e processo:

> "some (like Sidekiq) require additional infrastructure such as Redis."

Atenção ao enfileirar dentro de transação com backend Redis `[Rails]`:

> "This eliminates a class of race conditions common with Redis backends"

> "enabling enqueue_after_transaction_commit globally in ApplicationJob is the safest default."

A configuração do Sidekiq está na skill `rails-jobs`. Lá consta a diferença que importa para o servidor: dado de fila precisa de `maxmemory-policy noeviction` (o cache usa `allkeys-lfu`), por isso instâncias separadas.

## Cliente direto (`redis`)

Para cache, o `Rails.cache` já cuida de pool, compressão e falhas (seção Cache store). O cliente direto é para o que o cache store não cobre.

### Pool de conexões

`[redis-rb]`

> "The client does not provide connection pooling. Each Redis instance has one and only one connection to the server, and use of this connection is protected by a mutex."

> "heavily recommended to use the"

`connection_pool` gem:

```ruby
module MyApp
  def self.redis
    @redis ||= ConnectionPool::Wrapper.new do
      Redis.new(url: ENV["REDIS_URL"])
    end
  end
end

MyApp.redis.incr("some-counter")
```

`[Testado]` O exemplo funciona; 5 threads com `ConnectionPool` somaram os 100 incrementos certos.

`[connection_pool]` O wrapper é prático, mas:

> "so you'll want to port your performance sensitive code to use `with` as soon as possible."

```ruby
pool = ConnectionPool.new(size: 5, timeout: 5) { Redis.new(url: ENV["REDIS_URL"]) }
pool.with { |redis| redis.get("some-count") }
```

> "If all the objects in the connection pool are in use, `with` will block until one becomes available."

O README do `redis-client` dimensiona o pool pelas threads do Rails: `size: Integer(ENV.fetch("RAILS_MAX_THREADS", 5))`.

> "Avoid `Timeout.timeout` in your Ruby code or you can see occasional silent corruption and mysterious errors."

### Conexão e senha

```ruby
redis = Redis.new(url: "redis://:p4ssw0rd@10.0.1.1:6380/15")
redis = Redis.new(username: 'myname', password: 'mysecret')   # ACL
```

> "The client expects passwords with special characters to be URL-encoded"

(ou seja, `CGI.escape(password)`). Os exemplos do Rails leem a URL de `ENV["REDIS_URL"]`; siga o mesmo caminho do projeto para a URL com credenciais.

### Timeouts, reconexão e erros

> "Starting in version 5.0, the default for each is 1."

```ruby
Redis.new(
  :connect_timeout => 0.2,
  :read_timeout    => 1.0,
  :write_timeout   => 0.5
)
Redis.new(reconnect_attempts: 3)
Redis.new(reconnect_attempts: [0, 0.25, 1])
```

```ruby
redis.get("some-key") # this may be retried
redis.disable_reconnection do
  redis.incr("some-counter") # this won't be retried.
end
```

Reconexão repete o comando; use `disable_reconnection` em comandos que não podem executar duas vezes (como `INCR`). O `redis-client` avisa o mesmo:

> "Retrying may cause commands to be issued more than once to the server"

Erros:

```ruby
begin
  redis.ping
rescue Redis::BaseError => e
  e.inspect
end
```

### Pipeline e transação

> "it is better to send them as batches each containing a reasonable number, for instance 10k commands"

```ruby
redis.pipelined do |pipeline|
  pipeline.set "foo", "bar"
  pipeline.incr "baz"
end
# => ["OK", 1]
```

> "Commands must be called on the yielded objects. If you call methods on the original client objects from inside a pipeline, they will be sent immediately"

```ruby
redis.multi do |transaction|
  transaction.set "foo", "bar"
  transaction.incr "baz"
end
# => ["OK", 1]
```

`pipelined(exception: false)` devolve os erros dentro do array em vez de levantar. `[Testado]` com `redis` 6.1.1 o objeto de erro é `RedisClient::WrongTypeError` (subclasse de `RedisClient::CommandError`), e **não** `Redis::CommandError`. O `result.is_a?(Redis::CommandError)` do README não pega esse erro; use `result.is_a?(StandardError)` ou `RedisClient::CommandError`.

### `redis-client` (baixo nível)

`[redis-client]` Fala RESP3 direto, com pool próprio:

```ruby
redis_config = RedisClient.config(host: "10.0.1.1", port: 6380, db: 15)
redis = redis_config.new_pool(timeout: 0.5, size: Integer(ENV.fetch("RAILS_MAX_THREADS", 5)))

redis.call("PING") # => "PONG"
```

> "`redis-client` doesn't protect against concurrent access. To use `redis-client` in concurrent environments, you MUST use a connection pool, or have one client per Thread or Fiber."

`reconnect_attempts` começa em 0 neste cliente. Para cache:

> "When Redis is used as a cache and a connection error happens, you may not want to retry as it might take longer than to recompute the value."

Nesse caso o README sugere circuit breaker (`circuit_breaker:` na config). Use o cliente que o projeto já usa.

## Chaves

`[Redis]`

> "Redis doesn't support namespaces or other categories for keys, so you must take care to avoid name collisions."

> "Try to stick with a schema. For instance "object-type:id" is a good idea, as in "user:1000"."

> "Very long keys are not a good idea."

Dois pontos (`:`) separam as seções do nome. Expiração:

```ruby
redis.set("key", "value", ex: 10)
```

`ex:` é em segundos (`[Redis]` documenta `SET key 100 ex 10`; `[Testado]` com `redis-rb`). Chave gravada sem TTL só sai por `DEL` ou por eviction; defina TTL nas chaves que devem sumir. No `Rails.cache` vale a regra do Rails: sem `expires_in`, a expiração fica por conta da política de eviction do servidor.

### Nunca `KEYS` em código da aplicação

> "Don't use KEYS in your regular application code."

> "it can be used in production without the downside of commands like KEYS or SMEMBERS that may block the server for a long time"

Use `SCAN`. `[Testado]` `redis.scan_each(match: "scan:*") { |key| … }` em `redis-rb`; no `redis-client`: `redis.scan("MATCH", "pattern:*") { |key| … }`.

## Segurança

`[Redis]`

> "Redis is designed to be accessed by trusted clients inside trusted environments."

> "Access to the Redis port should be denied to everybody but trusted clients in the network"

> "a single FLUSHALL command can be used by an external attacker to delete the whole data set."

```
bind 127.0.0.1
```

> "By default, Redis does not require any authentication and listens to all the network interfaces."

- **Autenticação.** Prefira ACL; `requirepass` é o método antigo:
  > "The recommended authentication method, introduced in Redis 6, is via Access Control Lists"
- **Criptografia.** O `AUTH` e os comandos trafegam sem criptografia:
  > "Since the AUTH command, like every other Redis command, is sent unencrypted, it does not protect against an attacker who has enough access to the network to perform eavesdropping."

  A saída para isso é TLS (`rediss://` mais `ssl_params`), útil quando o tráfego passa por rede que não é só sua:
  > "Redis has optional support for TLS on all communication channels"

  ```ruby
  redis = Redis.new(
    :url        => "rediss://:p4ssw0rd@10.0.1.1:6381/15",
    :ssl_params => {
      :ca_file => "/path/to/ca.crt"
    }
  )
  ```
- **Usuário sem privilégio no sistema:**
  > "Redis does not require root privileges to run. It is recommended to run it as an unprivileged redis user that is only used for this purpose."

### ACL com o mínimo necessário

> "trusted clients have just the minimum access level to the database in order to perform the work needed"

> "a worker that fetches delayed jobs from Redis does not need permission to call FLUSHALL, FLUSHDB, or SWAPDB."

> "Every new connection is capable of calling every possible command and accessing every key"

O usuário `default` aceita tudo sem senha até você mudar. `[Testado]` Medi os comandos que o `redis_cache_store` envia (`HELLO`, `CLIENT SETINFO`, `GET`, `SET`, `MGET`, `UNLINK`, `INCRBY`, `SCAN`, `INFO`) e criei um usuário restrito às chaves do namespace. O cache store inteiro funcionou com ele (`write`, `fetch`, `write_multi`, `read_multi`, `exist?`, `delete`, `increment`, `decrement`, `delete_matched`, `clear` com namespace e `stats`), `ACL LOG` ficou vazio, e fora do namespace e `FLUSHALL` foram negados:

```
ACL SETUSER cacheapp on >SENHA ~myapp-cache:* +get +set +mget +mset +unlink +del +exists +scan +incrby +hello +client|setinfo +info +ping
```

```
redis://cacheapp:SENHA@host:6379/0
```

Esse usuário vale para o cache com `namespace: "myapp-cache"`. Para outros usos (Action Cable, Sidekiq, código próprio) meça os comandos e as chaves que eles usam; não reaproveite a lista. `SENHA` com caractere especial precisa de `CGI.escape`.

## Operação em produção

`[Redis]` Resumo da página de administração:

- `vm.overcommit_memory = 1` no `/etc/sysctl.conf`:
  > "Set the Linux kernel overcommit memory setting to 1."
- Transparent Huge Pages desligado: `echo never > /sys/kernel/mm/transparent_hugepage/enabled`.
- Limite `maxmemory` abaixo da memória livre real: "if you think you have 10 GB of free memory, set it to 8 or 9".
- Com persistência (RDB ou reescrita de AOF) o uso de memória pode dobrar:
  > "Redis can use up to 2 times the memory normally used"
- Com replicação, o servidor grava RDB mesmo sem persistência:
  > "If you use replication, Redis performs RDB saves even if persistence is disabled."

### Persistência (quando o Redis guarda dados que não podem ser perdidos)

`[Redis]` Opções: RDB (snapshot), AOF (log de escritas), as duas, ou nenhuma.

> "The general indication you should use both persistence methods is if you want a degree of data safety comparable to what PostgreSQL can provide you."

> "The suggested (and default) policy is to fsync every second."

```
appendonly yes
```

Faça backup do RDB periodicamente e leve uma cópia para fora da máquina; a página de persistência descreve o procedimento (cron com `find` para apagar snapshots antigos, transferência diária). Para trocar de RDB para AOF num servidor em uso, siga o procedimento da página (ligar com `CONFIG SET appendonly yes`, atualizar o `redis.conf`, esperar o rewrite); o aviso dela é que só mudar o arquivo e reiniciar pode perder dados.

### Alta disponibilidade (Sentinel)

`[redis-rb]` O cliente faz failover automático com Sentinel:

```ruby
SENTINELS = [{ host: "127.0.0.1", port: 26380 },
             { host: "127.0.0.1", port: 26381 }]

redis = Redis.new(name: "mymaster", sentinels: SENTINELS, role: :master)
```

`[Testado]` O cache store do Rails aceita as mesmas opções (a `url` é o nome do master):

```ruby
config.cache_store = :redis_cache_store, { url: "redis://mymaster", sentinels: SENTINELS, role: :master }
```

`[Testado]` Failover real, com 1 master, 1 réplica e 1 Sentinel (`down-after-milliseconds 2000`), escrevendo de 0,5 em 0,5 s pelos dois clientes e dando `kill -9` no master:

| Cliente | Durante o failover (~3 s) | Depois |
|---|---|---|
| `Redis.new` (redis-rb) | **levanta** `Redis::CannotConnectError` | volta ao normal no novo master |
| `redis_cache_store` | falha **em silêncio** (o `error_handler` recebeu `Redis::CannotConnectError`) | volta ao normal no novo master |

Para o cliente direto, isso significa tratar `Redis::BaseError` onde a falha de um instante não pode derrubar a requisição. Número de Sentinels, quorum e tempos são decisão de infraestrutura; consulte a documentação do Redis Sentinel.

Com senha no Redis e no Sentinel, informe as duas credenciais; o README avisa que o Sentinel não usa as credenciais do Redis:

> "If you specify a username and/or password at the top level for your main Redis instance, Sentinel *will not* use those credentials."

Para cluster, o README indica o gem `redis-clustering`. Sentinel, réplica e cluster têm documentação própria no Redis; consulte-a antes de montar.

## Dev container

`[Gerador]` `rails new --devcontainer` (Redis vem ligado por padrão) acrescenta ao `.devcontainer/compose.yaml`:

```yaml
  redis:
    image: valkey/valkey:8
    restart: unless-stopped
    volumes:
    - redis-data:/data
```

e, no `devcontainer.json`, `"REDIS_URL": "redis://redis:6379/1"` e a porta `6379` em `forwardPorts`. O serviço se chama `redis` e a imagem é a do Valkey, um servidor compatível com o protocolo.

## Teste

`[Rails]` No ambiente de teste, `:null_store` para o cache e o adapter `test` do Action Cable (`cable.yml`). Testes com Redis real ficam para a skill de testes, ainda por criar.

## Revisão

Em cada achado, informe arquivo, linha e fonte.

1. Redis é o que o projeto quer? Solid Cache/Queue/Cable estão trocados de propósito?
2. Cache em servidor próprio, com `maxmemory` e `maxmemory-policy allkeys-*`?
3. Timeouts do cache baixos e `error_handler` configurado?
4. `namespace` (cache) e `channel_prefix` (Action Cable) quando o servidor é compartilhado?
5. Cliente direto atrás de `ConnectionPool`, sem `Redis.new` global compartilhado entre threads?
6. Nenhum `KEYS` no código da aplicação (usar `SCAN`)?
7. TTL nas chaves que devem expirar; nomes `objeto:id`?
8. URL com credenciais vinda de `ENV`, como nos exemplos do Rails, com a senha URL-encoded; ACL em vez do usuário `default` sem senha; TLS quando o tráfego sai da rede confiável?
9. Porta do Redis fechada para fora?
10. Persistência de acordo com o papel do servidor (cache sem; dados com RDB, AOF ou as duas)?

## Fontes

- https://guides.rubyonrails.org/caching_with_rails.html
- https://guides.rubyonrails.org/action_cable_overview.html
- https://guides.rubyonrails.org/active_job_basics.html
- https://api.rubyonrails.org/classes/ActiveSupport/Cache/RedisCacheStore.html
- https://github.com/redis/redis-rb/blob/v6.1.1/README.md
- https://github.com/redis-rb/redis-client/blob/v0.31.0/README.md
- https://github.com/mperham/connection_pool/blob/v3.0.3/README.md
- https://redis.io/docs/latest/operate/oss_and_stack/management/security/
- https://redis.io/docs/latest/operate/oss_and_stack/management/security/acl/
- https://redis.io/docs/latest/develop/reference/eviction/
- https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/
- https://redis.io/docs/latest/operate/oss_and_stack/management/admin/
- https://redis.io/docs/latest/develop/using-commands/keyspace/
- https://redis.io/docs/latest/develop/using-commands/pipelining/
