---
name: rails-ci-cd
description: Montar e revisar o pipeline de CI/CD de projetos Ruby on Rails 8 no GitHub Actions - workflow de CI (lint, segurança, testes com banco, build da imagem), bin/ci, cache, permissões mínimas, Dependabot e deploy com Kamal (ambientes, segredos, bloqueio, rollback). Use sempre que a tarefa criar, alterar ou revisar .github/workflows, config/ci.rb, dependabot.yml ou o deploy automatizado de um app Rails.
---

# CI/CD para Ruby on Rails

O ponto de partida são os arquivos **gerados pelo próprio Rails 8.1.4.1** (`rails new -d postgresql`): `.github/workflows/ci.yml`, `.github/dependabot.yml`, `config/ci.rb` e `bin/ci`. O deploy usa o **Kamal 2** (o deploy padrão do Rails 8). Cada recomendação tem o trecho original e a fonte, ou está marcada.

Antes de mexer, olhe o projeto. Não acrescente prática que não esteja aqui sem dizer ao usuário de onde vem.

## Fontes e marcações

| Marca | Significa |
|---|---|
| `[GitHub]` | docs.github.com (Actions, Dependabot, ambientes, segurança) |
| `[setup-ruby]` | README de `ruby/setup-ruby` |
| `[Rails]` | Rails Guides, API e notas da versão 8.1 |
| `[Kamal]` | documentação do Kamal (kamal-deploy.org) |
| `[Docker]` | docs.docker.com e README de `docker/build-push-action` |
| `[Brakeman]` `[bundler-audit]` | README de cada gem |
| `[Gerador]` | o que `rails new` 8.1.4.1 gera |
| `[Testado]` | executado em app Rails descartável (Rails 8.1.4.1, Ruby 4.0.x, Kamal 2.12.0, Brakeman 8.1.1, PostgreSQL local) |
| `[Decisão]` | escolha desta skill, com o motivo; não vem de documentação |

Tudo que depende de rodar no GitHub (runners, cache, services, concorrência, ambientes) **não foi executado**: não havia repositório no GitHub para isso. A seção "O que foi testado" diz exatamente o que foi e o que não foi.

## Antes de mexer

Olhe, nesta ordem, e **pergunte ao usuário o que não der para descobrir**. Não invente.

1. `.github/workflows/`, `config/ci.rb`, `bin/ci`, `.github/dependabot.yml`: o que já existe.
2. Banco (`config/database.yml`), Redis (`REDIS_URL`, `config/cable.yml`), Solid Queue ou Sidekiq: o job de teste precisa subir os mesmos serviços.
3. JavaScript: `importmap-rails` (`bin/importmap`), bun ou node. O passo de auditoria muda.
4. Testes de sistema (`test/system`): precisam de navegador.
5. Deploy: `config/deploy.yml` (Kamal)? Registro de imagens (GHCR, Docker Hub, ECR)? Quais servidores e ambientes (só produção, ou também staging)?
6. Plano do GitHub e visibilidade do repositório: revisores obrigatórios e outras regras de ambiente dependem disso (veja "Ambientes").
7. Branch padrão (`main`?), nome e política de proteção da branch.

## Escopo

Esta skill cobre **GitHub Actions + Kamal**. Outros provedores de CI (GitLab CI, CircleCI) e outros destinos de deploy (ECS, Kubernetes, PaaS) não são cobertos: os princípios de segurança e de cache valem, mas os arquivos mudam e a skill não afirma nada sobre eles. Dockerfile e Compose estão em `rails-docker`; Redis em `rails-redis`; jobs em `rails-jobs`.

## O que o Rails gera `[Gerador]`

`ci.yml` gerado, com `-d postgresql`:

| Job | O que roda | Observação |
|---|---|---|
| `scan_ruby` | `bin/brakeman --no-pager` e `bin/bundler-audit` | segurança estática e gems vulneráveis |
| `scan_js` | `bin/importmap audit` | só existe se o app usa importmap |
| `lint` | `bin/rubocop -f github` | com cache do RuboCop |
| `test` | `bin/rails db:test:prepare test` | serviço `postgres`; `redis` comentado |
| `system-test` | `bin/rails db:test:prepare test:system` | guarda screenshots se falhar |

O template do Rails 8-1-stable inclui `scan_ruby` só se Brakeman ou bundler-audit estiverem no app, `scan_js` só com importmap, `lint` só com RuboCop, `test` só se o app tem testes, e `system-test` só se o app não é API e não foi gerado com `--skip-system-test`.

`.github/dependabot.yml` gerado: `bundler` e `github-actions`, ambos `weekly`, `open-pull-requests-limit: 10`.

`config/ci.rb`, executado por `bin/ci`:

```ruby
# Run using bin/ci

CI.run do
  step "Setup", "bin/setup --skip-server"

  step "Style: Ruby", "bin/rubocop"

  step "Security: Gem audit", "bin/bundler-audit"
  step "Security: Importmap vulnerability audit", "bin/importmap audit"
  step "Security: Brakeman code analysis", "bin/brakeman --quiet --no-pager --exit-on-warn --exit-on-error"
  step "Tests: Rails", "bin/rails test"
  step "Tests: Seeds", "env RAILS_ENV=test bin/rails db:seed:replant"

  # Optional: Run system tests
  # step "Tests: System", "bin/rails test:system"
  # ...
end
```

> "Starting with Rails 8.1, a default `bin/ci` and `config/ci.rb` file are created to provide out-of-the-box CI."

Os mesmos passos existem nos dois lugares (workflow e `bin/ci`). O workflow gerado separa em jobs paralelos; o `bin/ci` roda em sequência na máquina de quem chama.

## CI local (`bin/ci`) e CI na nuvem

> "Developer machines have gotten incredibly quick with loads of cores, which make them great local runners of even relatively large test suites."

O Rails 8.1 oferece o `bin/ci` como CI local e, opcionalmente, marca o commit como verde com `gh signoff`:

> "The optional integration with gh ensures that PRs must be signed off by a passing CI run in order to be eligible to be merged."

`ActiveSupport::ContinuousIntegration`:

> "Sets the CI environment variable to "true" to allow for conditional behavior in the app, like enabling eager loading and disabling logging."

**Padrão desta skill `[Decisão]`:** o workflow do GitHub é o CI oficial (é ele que bloqueia o merge e o deploy). O `bin/ci` é o mesmo conjunto de verificações para rodar antes do push. Quando você adicionar ou remover uma verificação, mude **os dois**, senão o resultado local deixa de prever o resultado do GitHub. O `gh signoff` só serve se a equipe decidir trocar o CI na nuvem por CI local; não o ligue junto com o workflow sem o usuário pedir.

`[Testado]` `bin/ci` completo contra PostgreSQL, em app recém-gerado:

| Etapa | 1ª execução | Causa | 2ª execução |
|---|---|---|---|
| Setup, RuboCop, bundler-audit, testes, seeds | passou | | passou |
| Importmap audit | falhou em 0,00s | `bin/importmap` não existia: o app foi criado com `--skip-bundle`, que pula a instalação do importmap. `bin/rails importmap:install` criou o arquivo | passou |
| Brakeman | falhou (exit 3) | `.ruby-version` apontava um Ruby que o Brakeman marca como vulnerável (Confidence: High, arquivo `.ruby-version`) | passou depois de trocar `.ruby-version` por uma versão corrigida |

Resultado final: `✅ Continuous Integration passed in 8.75s`, 7 etapas verdes. Detalhe do teste: só o **arquivo** `.ruby-version` foi trocado; o interpretador que rodou os comandos continuou o mesmo (o asdf local não o trocou). Por isso a conclusão válida é: o Brakeman lê o arquivo `.ruby-version`, então um Ruby desatualizado declarado ali derruba o CI mesmo com os testes verdes. A correção é atualizar o Ruby do projeto, não ignorar o alerta.

## Variáveis que o CI define

> "Always set to true. You can use this variable to differentiate when tests are being run locally or by GitHub Actions."

Essa é a descrição da variável `CI` `[GitHub]`. O `config/environments/test.rb` gerado depende dela:

```ruby
config.eager_load = ENV["CI"].present?
```

> "it's recommended that you enable it in continuous integration systems to ensure eager loading is working properly before deploying your code."

Ou seja, no GitHub os testes rodam com eager load ligado, e uma constante que só quebra em produção quebra no CI. Localmente use `CI=true bin/rails test` para reproduzir.

## O workflow de CI completo

O arquivo abaixo parte do gerado e muda os pontos listados depois dele. Todas as mudanças têm documentação ou estão marcadas. Os blocos YAML desta skill foram validados contra o JSON Schema público de workflows (SchemaStore) `[Testado]`.

```yaml
name: CI

on:
  pull_request:
  push:
    branches: [ main ]

# Least privilege for GITHUB_TOKEN; jobs that need more declare it themselves.
permissions:
  contents: read

# One run per branch or pull request; a new push cancels the previous run,
# except on main, where every push runs to completion.
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: ${{ github.ref != 'refs/heads/main' }}

jobs:
  scan_ruby:
    runs-on: ubuntu-latest
    timeout-minutes: 10

    steps:
      - name: Checkout code
        uses: actions/checkout@d23441a48e516b6c34aea4fa41551a30e30af803 # v6

      - name: Set up Ruby
        uses: ruby/setup-ruby@v1
        with:
          bundler-cache: true

      - name: Scan for common Rails security vulnerabilities using static analysis
        run: bin/brakeman --no-pager

      - name: Scan for known security vulnerabilities in gems used
        run: bin/bundler-audit

  scan_js:
    runs-on: ubuntu-latest
    timeout-minutes: 10

    steps:
      - name: Checkout code
        uses: actions/checkout@d23441a48e516b6c34aea4fa41551a30e30af803 # v6

      - name: Set up Ruby
        uses: ruby/setup-ruby@v1
        with:
          bundler-cache: true

      - name: Scan for security vulnerabilities in JavaScript dependencies
        run: bin/importmap audit

  lint:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    env:
      RUBOCOP_CACHE_ROOT: tmp/rubocop
    steps:
      - name: Checkout code
        uses: actions/checkout@d23441a48e516b6c34aea4fa41551a30e30af803 # v6

      - name: Set up Ruby
        uses: ruby/setup-ruby@v1
        with:
          bundler-cache: true

      - name: Prepare RuboCop cache
        uses: actions/cache@0057852bfaa89a56745cba8c7296529d2fc39830 # v4
        env:
          DEPENDENCIES_HASH: ${{ hashFiles('.ruby-version', '**/.rubocop.yml', '**/.rubocop_todo.yml', 'Gemfile.lock') }}
        with:
          path: ${{ env.RUBOCOP_CACHE_ROOT }}
          key: rubocop-${{ runner.os }}-${{ env.DEPENDENCIES_HASH }}-${{ github.ref_name == github.event.repository.default_branch && github.run_id || 'default' }}
          restore-keys: |
            rubocop-${{ runner.os }}-${{ env.DEPENDENCIES_HASH }}-

      - name: Lint code for consistent style
        run: bin/rubocop -f github

  test:
    runs-on: ubuntu-latest
    timeout-minutes: 20

    services:
      postgres:
        image: postgres:17
        env:
          POSTGRES_USER: postgres
          POSTGRES_PASSWORD: postgres
        ports:
          - 5432:5432
        options: --health-cmd="pg_isready" --health-interval=10s --health-timeout=5s --health-retries=3

    steps:
      - name: Install packages
        run: sudo apt-get update && sudo apt-get install --no-install-recommends -y libpq-dev libvips

      - name: Checkout code
        uses: actions/checkout@d23441a48e516b6c34aea4fa41551a30e30af803 # v6

      - name: Set up Ruby
        uses: ruby/setup-ruby@v1
        with:
          bundler-cache: true

      - name: Run tests
        env:
          RAILS_ENV: test
          DATABASE_URL: postgres://postgres:postgres@localhost:5432
        run: bin/rails db:test:prepare test

  system-test:
    runs-on: ubuntu-latest
    timeout-minutes: 20

    services:
      postgres:
        image: postgres:17
        env:
          POSTGRES_USER: postgres
          POSTGRES_PASSWORD: postgres
        ports:
          - 5432:5432
        options: --health-cmd="pg_isready" --health-interval=10s --health-timeout=5s --health-retries=3

    steps:
      - name: Install packages
        run: sudo apt-get update && sudo apt-get install --no-install-recommends -y libpq-dev libvips

      - name: Checkout code
        uses: actions/checkout@d23441a48e516b6c34aea4fa41551a30e30af803 # v6

      - name: Set up Ruby
        uses: ruby/setup-ruby@v1
        with:
          bundler-cache: true

      - name: Run System Tests
        env:
          RAILS_ENV: test
          DATABASE_URL: postgres://postgres:postgres@localhost:5432
        run: bin/rails db:test:prepare test:system

      - name: Keep screenshots from failed system tests
        uses: actions/upload-artifact@ea165f8d65b6e75b540449e92b4886f43607fa02 # v4
        if: failure()
        with:
          name: screenshots
          path: ${{ github.workspace }}/tmp/screenshots
          if-no-files-found: ignore

  docker-build:
    runs-on: ubuntu-latest
    timeout-minutes: 20

    steps:
      - name: Checkout code
        uses: actions/checkout@d23441a48e516b6c34aea4fa41551a30e30af803 # v6

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@f87e5991a6d7451dcb8d9637bfbc97413f497069 # v4

      - name: Build image (no push)
        uses: docker/build-push-action@c3c9e263c25d99ce0380d002d59b67737d91b0dc # v7
        with:
          context: .
          push: false
          cache-from: type=gha
          cache-to: type=gha,mode=max

  deploy:
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    needs: [scan_ruby, scan_js, lint, test, system-test, docker-build]
    runs-on: ubuntu-latest
    timeout-minutes: 30
    environment: production
    concurrency:
      group: deploy-production
      cancel-in-progress: false

    steps:
      - name: Checkout code
        uses: actions/checkout@d23441a48e516b6c34aea4fa41551a30e30af803 # v6

      - name: Set up Ruby
        uses: ruby/setup-ruby@v1
        with:
          bundler-cache: true

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@f87e5991a6d7451dcb8d9637bfbc97413f497069 # v4

      - name: Expose GitHub Runtime for the Kamal build cache
        uses: crazy-max/ghaction-github-runtime@3cb05d89e1f492524af3d41a1c98c83bc3025124 # v3

      - name: Deploy with Kamal
        env:
          KAMAL_REGISTRY_PASSWORD: ${{ secrets.KAMAL_REGISTRY_PASSWORD }}
          RAILS_MASTER_KEY: ${{ secrets.RAILS_MASTER_KEY }}
          SSH_PRIVATE_KEY: ${{ secrets.SSH_PRIVATE_KEY }}
        run: bundle exec kamal deploy --lock-wait
```

Os SHAs foram lidos da API do GitHub (tags `v6`, `v4`, `v7` etc.) em 2026-12-08. Eles envelhecem: quem os mantém é o Dependabot (veja a seção própria). Remova do arquivo o que o app não tem: `scan_js` sem importmap, `system-test` em app API ou sem testes de sistema, `docker-build` e `deploy` se não houver Dockerfile/Kamal, e tire o job removido da lista `needs` do `deploy`.

### O que mudou em relação ao gerado e por quê

**1. `permissions: contents: read` no topo**

> "It's good security practice to set the default permission for the GITHUB_TOKEN to read access only for repository contents."

> "If you specify the access for any of these permissions, all of those that are not specified are set to none."

Se um job precisar de mais (por exemplo `packages: write`), ele declara no próprio job.

**2. `concurrency` com cancelamento em branch e PR**

> "To also cancel any currently running job or workflow in the same concurrency group, specify cancel-in-progress: true."

> "you can specify cancel-in-progress as an expression with any of the allowed expression contexts."

O exemplo da documentação para não cancelar em certas branches usa a mesma forma de expressão. Em `main` o valor é `false`: todo push em `main` roda inteiro, porque é dele que sai o deploy. O grupo usa `github.workflow` porque:

> "If you have multiple workflows in the same repository, concurrency group names must be unique across workflows to avoid canceling in-progress jobs or runs from other workflows."

**3. `timeout-minutes` em todo job**

> "The maximum number of minutes to let a job run before GitHub automatically cancels it. Default: 360"

O padrão é 6 horas: um job travado consome 6 horas de runner. Os valores 10/20/30 do exemplo são **ponto de partida `[Decisão]`**, não vêm de documentação; meça o tempo real do projeto e ajuste.

**4. Actions fixadas em SHA, exceto `ruby/setup-ruby`**

> "Pin references to actions to a commit SHA in your workflow files."

> "If you’d like to specify a tag, then be sure that you trust the action's creators."

> "The best measure is to lock your workflow dependencies with a lockfile."

O README do `setup-ruby` diz o contrário para ele:

> "**Important:** Prefer `ruby/setup-ruby@v1`."

O motivo, no mesmo README: ao fixar em commit, só ficam disponíveis as versões de Ruby que existiam naquele commit. **`[Decisão]`:** SHA para as demais actions, `@v1` para `ruby/setup-ruby`, porque cada documento vale para a sua action. Se o repositório adotar o lockfile de dependências de workflow que o GitHub recomenda acima, siga a documentação dele no lugar do SHA manual (esta skill não tem a documentação do lockfile e não afirma como configurá-lo). O Dependabot atualiza `uses:` por SHA mantendo o comentário `# v6`:

> "Dependabot updates the version documentation of GitHub Actions when the comment is on the same line"

**5. `postgres:17` em vez de `postgres`.** O gerado usa `image: postgres` sem versão, que acompanha a última major. **`[Decisão]`:** fixe a major igual à do banco de produção (o `17` do exemplo é só ilustração; ajuste), para o teste rodar no mesmo motor que serve o usuário.

**6. Serviço de banco.** A documentação do GitHub sobre service containers:

> "All services must run in a container, so each service requires that you specify the container image."

Os parâmetros `--health-cmd`, `--health-interval`, `--health-timeout` e `--health-retries` vêm do gerado; o tutorial de PostgreSQL do GitHub usa os mesmos, com `--health-retries 5`, e o comentário do exemplo diz para que servem: "Set health checks to wait until postgres has started". Redis: descomente o serviço `redis` do arquivo gerado (`valkey/valkey:8`) e o `REDIS_URL`, só se o app usa Redis nos testes.

**7. `RAILS_MASTER_KEY` fora dos testes.** O gerado traz a linha comentada. Só habilite se algum teste lê `credentials`. Se habilitar:

> "Any user with write access to your repository has read access to all secrets configured in your repository."

Ou seja, a chave de produção em segredo de repositório é legível por quem tem escrita. Prefira uma chave/credencial de teste própria.

**8. `docker-build`** (novo, não existe no gerado). Compila a imagem sem publicar, para um Dockerfile quebrado falhar no pull request e não só no deploy. Usa o cache do GitHub Actions `[Docker]`:

> "If you build multiple images, each build will overwrite the cache of the previous, leaving only the final cache."

Com mais de uma imagem, dê um `scope` próprio a cada uma (`cache-from: type=gha,scope=<nome>`). O Dockerfile gerado começa com `# check=error=true`, então erros de lint do Dockerfile também falham o build `[Gerador]`. **Não foi executado** (ver "O que foi testado").

**9. `deploy`** é explicado na seção "CD com Kamal".

## Dependências entre jobs e checks obrigatórios

> "Use jobs.<job_id>.needs to identify any jobs that must complete successfully before this job will run."

> "If a job fails or is skipped, all jobs that need it are skipped unless the jobs use a conditional expression that causes the job to continue."

Por isso o `deploy` lista **todos** os jobs de verificação em `needs`: se um falhar, o deploy não roda. E cuidado com filtros de caminho (`paths`, `paths-ignore`) e de branch no `on:`:

> "If a workflow is skipped due to path filtering, branch filtering, or a commit message, then checks associated with that workflow will remain in a "Pending" state. A pull request that requires those checks to be successful will be blocked from merging."

O workflow desta skill não usa filtros de caminho justamente para o PR nunca ficar preso em "Pending". Se o projeto quiser economizar minutos com `paths-ignore`, saiba que isso trava PRs com check obrigatório que não rodou.

## Cache

**Gems:** deixe o `setup-ruby` fazer:

> "Note that any step doing `bundle install` (for the root `Gemfile`) or `gem install bundler` can be removed with `bundler-cache: true`."

> "So, please use `bundler-cache: true` instead and report any issue."

Não rode `bundle install` à mão nem use `actions/cache` para gems. Não mude o caminho do Bundler:

> "Therefore, the Bundler `path` should not be changed in your workflow for the cache to work (no `bundle config path`)."

Para `bundle config`, use variáveis de ambiente do job:

> "These can be replaced by `BUNDLE_*` environment variables, which are also faster."

Cache corrompido (gem com extensão nativa que depende de biblioteca do sistema): `cache-version: 1` `[setup-ruby]`.

**RuboCop:** o gerado usa `actions/cache` com `RUBOCOP_CACHE_ROOT`. A chave inclui o `run_id` só na branch padrão, para a branch padrão gerar um cache novo a cada execução e os PRs reaproveitarem o mais recente via `restore-keys`.

**Limites do cache do GitHub `[GitHub]`:**

> "GitHub will remove any cache entries that have not been accessed in over 7 days."

> "By default, the limit is 10 GB per repository"

Acima do limite, o GitHub remove os mais antigos (por último acesso); muita troca de cache é "cache thrashing". Isso importa para o `docker-build`, cujas camadas ocupam o mesmo orçamento de 10 GB.

**Escopo e segurança do cache:**

> "When a cache is created by a workflow run triggered on a pull request, the cache is created for the merge ref (refs/pull/.../merge)."

Ou seja, o cache criado num PR só é restaurado por reexecuções daquele PR; o que outros PRs reaproveitam é o cache da branch padrão (e da branch base). O GitHub diz como mantê-lo:

> "To retain the performance benefits of caching on the default branch scope, ensure there is a trusted workflow that keeps the cache updated, for example a CI build triggered by a push to the default branch."

Este workflow roda em `push` na `main`, então cumpre isso. E a regra do GitHub contra envenenamento de cache:

> "Save caches from trusted triggers."

## Testes

**Banco:** `bin/rails db:test:prepare test` carrega o schema no banco de teste.

`[Testado]` Com um model novo e sem `db/schema.rb` commitado, `db:test:prepare` falhou com "db/schema.rb doesn't exist yet". Em CI o schema vem do repositório: commite `db/schema.rb` (ou `db/structure.sql`) junto com a migration. Depois de `db:migrate`, o mesmo comando passou contra PostgreSQL (`1 runs, 0 failures`).

**Paralelismo:** o `test_helper.rb` gerado tem `parallelize(workers: :number_of_processors)`. A saída do Rails mostra `parallelization threshold is 50`: abaixo de 50 testes roda em um processo só. O guia:

> "You may want to parallelize your local test suite differently from your CI, so an environment variable is provided to be able to easily change the number of workers a test run should use:"

> "When parallelizing tests, Active Record automatically handles creating a database and loading the schema into the database for each process."

`[Testado]` Com 61 testes, `CI=true PARALLEL_WORKERS=3 bin/rails db:test:prepare test` passou e criou `cidemo_test_0`, `cidemo_test_1` e `cidemo_test_2` além de `cidemo_test`. (O guia fala em `test-database-0`; no PostgreSQL o sufixo real foi `_0`.) O usuário do banco do CI precisa de permissão para criar bancos: no serviço do exemplo ele é `postgres`.

**Seeds:** o `bin/ci` roda `env RAILS_ENV=test bin/rails db:seed:replant`. O workflow gerado não roda; se o projeto depende de seeds para subir, acrescente esse passo ao job `test`.

**Sistema:** `test:system` usa `capybara` + `selenium-webdriver` (Gemfile gerado) e precisa de navegador na máquina. O job gerado só instala `libvips` e `libpq-dev`; esta skill **não verificou** que o runner `ubuntu-latest` já traz o navegador necessário. Se o job de sistema falhar por falta de navegador, o job é que precisa instalá-lo. **Não foi executado aqui.**

## Segurança do pipeline

**Segredos.**

> "Sensitive data should never be stored as plaintext in workflow files."

Segredos entram por `secrets.*`, no **passo** que precisa (como no `deploy`), não no `env` do job inteiro: um passo de terceiros no mesmo job não os vê. O GitHub avisa:

> "Any user with write access to your repository has read access to all secrets configured in your repository."

Por isso segredos de produção ficam em **ambiente** (seção "Ambientes"), não no repositório.

**Injeção de script.** Nunca interpole contexto não confiável (título de PR, nome de branch, corpo de issue) direto em `run:`:

> "For inline scripts, the preferred approach to handling untrusted input is to set the value of the expression to an intermediate environment variable."

```yaml
- name: Check PR title
  env:
    TITLE: ${{ github.event.pull_request.title }}
  run: |
    if [[ "$TITLE" =~ ^octocat ]]; then
      echo "PR title starts with 'octocat'"
    fi
```

**`pull_request_target` e `workflow_run`.**

> "Avoid using the pull_request_target workflow trigger if it's not necessary."

O workflow desta skill usa `pull_request` e `push`, não `pull_request_target` nem `workflow_run`. Se alguma vez precisar deles, a regra do GitHub é não fazer checkout de código não confiável (PR de fork) num workflow com esses gatilhos.

**Quem pode mudar o workflow:**

> "You can use the CODEOWNERS feature to control how changes are made to your workflow files."

Acrescente `.github/workflows/` ao `CODEOWNERS` (e `config/deploy.yml`, `.kamal/`).

**Runners auto-hospedados:**

> "Self-hosted runners for GitHub do not have guarantees around running in ephemeral clean virtual machines, and can be persistently compromised by untrusted code in a workflow."

Esta skill usa runners hospedados pelo GitHub. Para auto-hospedado, leia a documentação de endurecimento do GitHub antes (não coberta aqui).

**Credenciais de nuvem (ECR, GCP, Azure):**

> "it's recommended that you consider using OpenID Connect to create short-lived, well-scoped access tokens for your workflow runs."

Com isso o job pede um token curto ao provedor e não guarda chave de longa duração em segredo. Exige `permissions: id-token: write` no job. A configuração por provedor não está nesta skill.

**Auditoria de dependências do app**

- Brakeman: sai com código diferente de zero se achar aviso. `[Brakeman]`:

> "By default, Brakeman will return a non-zero exit code if any security warnings are found or scanning errors are encountered."

`[Testado]` com aviso: `exit=3`; sem aviso: `exit=0`.

- bundler-audit: atualiza o banco de avisos e verifica o `Gemfile.lock`. `[bundler-audit]`:

> "Update the [ruby-advisory-db] and check `Gemfile.lock` (useful for CI runs):"

`[Testado]` com um lockfile contendo `rack (1.6.0)`: `Vulnerabilities found!`, `exit=1`. Avisos que não se aplicam ao app vão em `config/bundler-audit.yml`, na lista `ignore:` `[Gerador]`; cada entrada deve ter o motivo anotado no PR (a lista gerada traz só o placeholder `CVE-THAT-DOES-NOT-APPLY`).

- `bin/importmap audit`: vulnerabilidades dos pacotes JavaScript pinados.

## Dependabot

Gerado: `bundler` + `github-actions`, semanal. Acrescente agrupamento para reduzir o ruído:

```yaml
version: 2
updates:
- package-ecosystem: bundler
  directory: "/"
  schedule:
    interval: weekly
  open-pull-requests-limit: 10
  groups:
    minor-and-patch:
      update-types:
      - minor
      - patch
- package-ecosystem: github-actions
  directory: "/"
  schedule:
    interval: weekly
  open-pull-requests-limit: 10
```

`[GitHub]` Como `groups` se comporta:

> "All updates for dependencies that match a rule are combined in a single pull request."

> "Any outdated dependencies that do not match a rule are updated in individual pull requests."

Aqui `major` fica fora do grupo e gera um PR por dependência, que é onde está o risco de quebra. Há um período de espera padrão para versões novas:

> "Apply a default cooldown period of 3 days to version updates, even when cooldown is not configured."

O cooldown vale só para atualizações de versão, não para as de segurança. O arquivo acima foi validado contra o schema do Dependabot `[Testado]`. O `github-actions` é o que mantém os SHAs e os comentários `# v6` do workflow.

## CD com Kamal

O deploy é feito por um job do **mesmo workflow**, depois das verificações. **`[Decisão]`:** um único arquivo, com `needs`, em vez de um workflow separado disparado por `workflow_run`: a documentação do GitHub trata `workflow_run` como gatilho privilegiado (acesso a segredos e escrita), e `needs` entrega a mesma garantia ("só implanta se tudo passou") sem esse gatilho.

### O que o `kamal deploy` faz `[Kamal]`

1. "Log in to the Docker registry locally and on all servers."
2. Constrói a imagem, envia ao registro e puxa nos servidores.
3. Sobe o container novo.
4. "Tell kamal-proxy to route traffic to the new container once it is responding with `200 OK` to `GET /up` on port 80."
5. Para o container antigo e limpa imagens não usadas.

O `/up` existe no Rails gerado (`get "up" => "rails/health#show"`) `[Gerador]`.

> "If this is not set, then a local Git clone of the repo is used."

Ou seja, o Kamal constrói a partir do commit, não da árvore de trabalho. A versão implantada é o hash do Git.

### Configuração para rodar no CI

`config/deploy.yml` (valores de exemplo; use os do projeto):

```yaml
service: cidemo
image: example-org/cidemo

servers:
  web:
    - 192.0.2.10

proxy:
  ssl: true
  host: app.example.com

registry:
  server: ghcr.io
  username: example-org
  password:
    - KAMAL_REGISTRY_PASSWORD

env:
  secret:
    - RAILS_MASTER_KEY

ssh:
  user: deploy
  key_data:
    - SSH_PRIVATE_KEY

builder:
  arch: amd64
  cache:
    type: gha
```

`.kamal/secrets`: no CI não existe `config/master.key` (ele é ignorado pelo Git), então o arquivo lê **variáveis de ambiente**, não `cat config/master.key`:

```shell
KAMAL_REGISTRY_PASSWORD=$KAMAL_REGISTRY_PASSWORD
RAILS_MASTER_KEY=$RAILS_MASTER_KEY
SSH_PRIVATE_KEY=$SSH_PRIVATE_KEY
```

> "If you store secrets directly in `.kamal/secrets`, ensure that it is not checked into version control."

O arquivo acima não guarda valor nenhum, só referências, então pode ir ao Git (é o que o comentário do arquivo gerado diz). `env.secret` é tratado de forma diferente de `env.clear`:

> "Unlike clear values, secrets are not passed directly to the container but are stored in an env file on the host:"

**Chave SSH.** O Kamal aceita o nome de um segredo em `ssh.key_data`:

> "An array of strings, with each element of the array being a secret name."

Assim o job não precisa de ssh-agent nem de arquivo em `~/.ssh`. (Colocar a chave PEM crua em `key_data` é depreciado, segundo a mesma página.)

**Cache de build.** `builder.cache.type: gha` exige `docker/setup-buildx-action` e expor o runtime do GitHub:

> "Currently, Kamal only supports using the GHA cache or the Registry cache:"

Por isso o job tem `setup-buildx-action` e `ghaction-github-runtime`, exatamente como o exemplo da documentação do Kamal.

### Segredos do deploy

Crie no GitHub, no **ambiente `production`** (não no repositório): `KAMAL_REGISTRY_PASSWORD`, `RAILS_MASTER_KEY`, `SSH_PRIVATE_KEY`. Eles entram só no passo `Deploy with Kamal`.

**Registro de imagens `[Decisão]`:** o exemplo usa um segredo próprio de registro (`KAMAL_REGISTRY_PASSWORD`), não o `GITHUB_TOKEN`. O motivo é inferência, **não testada**:

> "The GITHUB_TOKEN expires when a job finishes or after a maximum of 24 hours."

e o Kamal faz login do Docker também nos servidores (passo 1 acima). Um token que expira no fim do job não serve de credencial permanente nos servidores. Se o projeto quiser usar o `GITHUB_TOKEN` com GHCR, adicione `permissions: packages: write` ao job e teste um `pull` no servidor depois do fim do job.

**Nunca rode `kamal config` no CI.** `[Testado]` com `SSH_PRIVATE_KEY=z`, o comando imprimiu `:key_data: - z`, ou seja, o valor do segredo. Os segredos do GitHub só são mascarados quando o runner reconhece o valor, e a documentação avisa que a redação automática não é garantida:

> "Because there are multiple ways a secret value can be transformed, automatic redaction is not guaranteed."

Use `kamal config` apenas localmente, com valores falsos, para validar o `deploy.yml`.

### Ambientes

O job `deploy` usa `environment: production`. No GitHub, esse ambiente deve ter:

> "Use required reviewers to require a specific person or team to approve workflow jobs that reference the environment."

> "A workflow job cannot access environment secrets until approval is granted by a reviewer."

> "Use deployment branches and tags to restrict which branches and tags can deploy to the environment."

Configure revisores obrigatórios (se a equipe quer aprovação humana) e restrinja o ambiente à `main`. Os segredos do ambiente:

> "Secrets stored in an environment are only available to workflow jobs that reference the environment."

**Limite do plano `[GitHub]`:** "If you are on a GitHub Free, GitHub Pro, or GitHub Team plan, required reviewers are only available for public repositories." Confirme o plano antes de prometer aprovação manual em repositório privado.

**Staging `[Decisão]`:** se existir, é outro ambiente do GitHub (`staging`) com segredos próprios e, no Kamal, um destino (`kamal deploy -d staging` lê `config/deploy.staging.yml` `[Kamal]`). Não crie o destino sem o usuário pedir.

### Concorrência de deploys

O job tem `concurrency: group: deploy-production, cancel-in-progress: false` para dois deploys não se atropelarem e um deploy em andamento não ser cancelado no meio. Além disso, o Kamal tem trava própria:

> "Commands that are unsafe to run concurrently will take a lock while they run."

> "Commands that take a lock automatically while they run (such as `kamal deploy`) fail immediately if the lock is already held."

Por isso o workflow usa `kamal deploy --lock-wait`, que espera a trava em vez de falhar. `[Testado]` em Kamal 2.12.0: `--lock-wait`, `--lock-wait-timeout` (padrão 900 s) e `--lock-wait-interval` (padrão 15 s) existem na ajuda do `kamal deploy`. Uma trava deixada por falha: `kamal lock status` e `kamal lock release`.

### Migrações no deploy

O `bin/docker-entrypoint` gerado roda `./bin/rails db:prepare` quando o container sobe o servidor `[Gerador]`. Pela ordem do Kamal (passos 3 a 5 acima), o container **novo** sobe e migra enquanto o **antigo** continua atendendo, até o `/up` do novo responder. **`[Decisão]`:** toda migração tem de ser compatível com a versão antiga do código rodando ao mesmo tempo (por exemplo, não remover nem renomear coluna que o código antigo ainda lê; faça em dois deploys). Esta é uma consequência da ordem documentada, não uma citação.

### Hooks, rollback e auditoria

Verificação extra antes de implantar `[Kamal]`:

> "For final checks before deploying, e.g., checking CI completed."

> "If the script returns a non-zero exit code, the command will be aborted."

Os scripts ficam em `.kamal/hooks/` com o nome do hook sem extensão (`pre-deploy`); o `kamal init` cria exemplos `.sample`. `--skip-hooks` desliga.

Rollback:

> "If you've discovered a bad deploy, you can quickly rollback to a previous image."

`kamal app containers -q` lista as versões antigas; `kamal rollback <versão>` volta. E:

> "Nothing needs to be downloaded from the registry."

(A imagem antiga continua no servidor.) Não rode `rollback` no workflow sem o usuário pedir; ele é uma ação manual de incidente. Auditoria:

> "Show the latest commands that have been run on each server."

Esse é o `kamal audit`.

### Jobs em segundo plano no deploy

Para Solid Queue ou Sidekiq em processo separado, o Kamal usa **roles`[Kamal]`**:

> "The most common use for this is to run web servers and job servers."

O `servers:` aceita um role `job` com `cmd` próprio (por exemplo `bin/jobs`). Detalhes de Solid Queue, Sidekiq, Puma plugin e desligamento limpo estão em `rails-jobs`; a configuração do role depende do projeto e não foi testada aqui.

## O que foi testado e o que não foi

**Testado (executado em app descartável Rails 8.1.4.1):**

| Item | Resultado |
|---|---|
| `bin/ci` completo contra PostgreSQL | 2 falhas explicadas (importmap ausente por `--skip-bundle`; Brakeman por `.ruby-version`), depois 7 etapas verdes em 8,75 s |
| `bin/rails db:test:prepare test` com `CI=true` e `DATABASE_URL` | passou; sem `db/schema.rb` falha com mensagem clara |
| Testes em paralelo (`PARALLEL_WORKERS=3`, 61 testes) | passou; criou `cidemo_test_0..2` |
| Brakeman (`bin/brakeman --no-pager`) | `exit=3` com aviso, `exit=0` sem aviso |
| bundler-audit com lockfile vulnerável | `exit=1`, `Vulnerabilities found!` |
| Validação do workflow e do Dependabot | contra o JSON Schema do SchemaStore; o validador **reprova** um arquivo quebrado (`timeout-minutes: abc`) e aprova o gerado e o desta skill |
| Kamal 2.12.0: `kamal config` | valida o `deploy.yml`; chave desconhecida falha com `unknown key: buidler`; segredo ausente **não** é detectado; imprime o valor de `key_data` |
| Kamal 2.12.0: `--lock-wait` | opções existem na ajuda do `deploy` |
| SHAs das actions | lidos da API do GitHub em 2026-12-08 |

**Não testado, e portanto não afirmado como funcionando:**

- Execução no GitHub: cancelamento por `concurrency`, caches, service containers, `needs`, ambientes e revisores, Dependabot real. Não havia repositório.
- `actionlint` (o ambiente bloqueou o download do binário); a validação foi pelo JSON Schema.
- `docker build`/`buildx` e o cache `gha`: o daemon Docker estava desligado.
- `kamal deploy`, `kamal rollback`, `kamal lock` e o login nos servidores de ponta a ponta: não havia servidor.
- Banco `postgres:17` do serviço: o teste local usou PostgreSQL 16.
- Testes de sistema (navegador) e `setup-ruby` em runner real.
- Se o `GITHUB_TOKEN` serve de senha do registro nos servidores (inferência, ver acima).
- Comportamento do build do Kamal com o checkout feito pelo runner.

## Revisão

Ao revisar um pipeline, confira:

1. O workflow tem `permissions` no topo (`contents: read`) e só os jobs que precisam de mais declaram mais?
2. Todo job tem `timeout-minutes`?
3. Há `concurrency`, sem cancelar a `main`?
4. Actions fixadas em SHA (exceto `ruby/setup-ruby@v1`), com comentário de versão, e o Dependabot cobrindo `github-actions`?
5. Nenhum segredo em texto no workflow, e nenhum contexto não confiável interpolado direto em `run:`?
6. Segredos de produção no **ambiente**, entrando só no passo que usa?
7. O job de testes sobe o mesmo banco (e Redis, se usado) da produção, com health check?
8. `db/schema.rb` (ou `structure.sql`) commitado?
9. Brakeman e bundler-audit falham o job; ignorados só com motivo registrado?
10. O `deploy` tem `needs` com **todas** as verificações, `if` restrito a push na `main`, `environment` protegido e `concurrency` sem cancelar?
11. `config/deploy.yml` e `.kamal/secrets` não têm valor de segredo, e `kamal config` não roda no CI?
12. As migrações são compatíveis com a versão anterior em execução durante o deploy?
13. `bin/ci` e o workflow executam as mesmas verificações?

## Fontes

- GitHub Docs: [Workflow syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax), [Secure use reference](https://docs.github.com/en/actions/reference/security/secure-use), [Dependency caching reference](https://docs.github.com/en/actions/reference/workflows-and-actions/dependency-caching), [Control the concurrency](https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/control-workflow-concurrency), [Deployments and environments](https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments), [OpenID Connect](https://docs.github.com/en/actions/concepts/security/openid-connect), [Use GITHUB_TOKEN](https://docs.github.com/en/actions/tutorials/authenticate-with-github_token), [PostgreSQL service containers](https://docs.github.com/en/actions/tutorials/use-containerized-services/create-postgresql-service-containers), [Variables reference](https://docs.github.com/en/actions/reference/workflows-and-actions/variables), [Dependabot options reference](https://docs.github.com/en/code-security/reference/supply-chain-security/dependabot-options-reference)
- [ruby/setup-ruby](https://github.com/ruby/setup-ruby)
- Rails: [8.1 release notes](https://guides.rubyonrails.org/8_1_release_notes.html), [Testing](https://guides.rubyonrails.org/testing.html), `ActiveSupport::ContinuousIntegration` (8-1-stable)
- Kamal: [deploy](https://kamal-deploy.org/docs/commands/deploy/), [lock](https://kamal-deploy.org/docs/commands/lock/), [rollback](https://kamal-deploy.org/docs/commands/rollback/), [audit](https://kamal-deploy.org/docs/commands/audit/), [environment variables](https://kamal-deploy.org/docs/configuration/environment-variables/), [builder](https://kamal-deploy.org/docs/configuration/builders/), [builder examples](https://kamal-deploy.org/docs/configuration/builder-examples/), [SSH](https://kamal-deploy.org/docs/configuration/ssh/), [roles](https://kamal-deploy.org/docs/configuration/roles/), [hooks](https://kamal-deploy.org/docs/hooks/overview/), [installation](https://kamal-deploy.org/docs/installation/)
- Docker: [GitHub Actions cache](https://docs.docker.com/build/cache/backends/gha/), [build-push-action](https://github.com/docker/build-push-action)
- [Brakeman](https://github.com/presidentbeef/brakeman), [bundler-audit](https://github.com/rubysec/bundler-audit)
