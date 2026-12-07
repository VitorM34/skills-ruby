---
name: rails-docker
description: Montar e revisar Dockerfile de produção e de desenvolvimento, .dockerignore e Docker Compose para projetos Ruby on Rails, com otimização de imagem, memória e custo em AWS, Google Cloud ou Azure. Use sempre que a tarefa criar, alterar ou revisar Dockerfile, compose.yaml, dev container ou o deploy em container de um app Ruby.
---

# Docker para Ruby on Rails

Os arquivos base são os **gerados pelo próprio Rails 8.1.4.1** (`rails new -d postgresql --devcontainer`). As recomendações têm o trecho original e a fonte: Docker, Rails Guides, AWS, Google Cloud e Azure.

Antes de mudar algo, olhe o projeto: `.ruby-version`, `Gemfile.lock`, banco, `Dockerfile` e compose existentes. Ajuste pacotes, nome do app e versões ao projeto. Não acrescente prática que não esteja aqui sem dizer ao usuário de onde vem.

## Padrão a seguir em todo projeto

| Item | Padrão | Origem |
|---|---|---|
| Imagem de produção | `docker.io/library/ruby:<versão do .ruby-version>-slim` | Dockerfile do Rails |
| Imagem de desenvolvimento | `ghcr.io/rails/devcontainer/images/ruby:<versão>` | Dev container do Rails |
| Estágios | `base`, `build` (descartável) e final | Dockerfile do Rails |
| Usuário | não root (`1000:1000`) | Dockerfile do Rails |
| Memória | `jemalloc` | Dockerfile e guia do Rails |
| Contexto | `.dockerignore` | Docker e Rails |

O que muda por projeto: versão do Ruby, banco e pacotes do sistema, nome do app, processo (web ou job).

## Comandos

Produção (cabeçalho do Dockerfile do Rails):

```bash
docker build -t demo .
docker run -d -p 80:80 -e RAILS_MASTER_KEY=<valor de config/master.key> --name demo demo
```

Imagem base atualizada e sem cache [Docker]:

```bash
docker build --pull --no-cache -t my-image:my-tag .
```

Parar em um estágio, para depurar o build [Docker]:

```bash
docker build --target build -t demo-build .
```

Mais de uma arquitetura, para rodar também em ARM [Docker]. Docker Desktop e Docker Engine 29.0+ usam o image store containerd por padrão e não precisam de configuração; em Engine mais antigo, ative o containerd ou crie um builder com o driver `docker-container`:

```bash
docker buildx build --platform linux/amd64,linux/arm64 .
```

Compose [Docker]:

```bash
docker compose up -d
docker compose build web
docker compose up --no-deps -d web
```

## Como diminuir o tempo de build

- Passos caros no início, os que mudam muito no fim.
  > "try to make expensive steps appear near the beginning of the Dockerfile"
- Mantenha o contexto pequeno com `.dockerignore`.
  > "Keeping the context as small as possible reduces the amount of data"
- Bind mount evita camadas desnecessárias.
  > "Using bind mounts can help you avoid unnecessary layers"
- Cache mount baixa só pacotes novos ou alterados.
  > "you only download new or changed packages"
- Em CI, use cache externo.
  > "External caches are especially useful for CI/CD pipelines"
- Estágios podem rodar em paralelo.
  > "Using multiple stages can also let you build more efficiently by executing"

No Dockerfile do Rails a ordem já é essa: `Gemfile` e `Gemfile.lock` são copiados e instalados antes do código.

O exemplo Ruby de cache mount do Docker:

```dockerfile
RUN --mount=type=cache,target=/root/.gem \
    bundle install
```

O Dockerfile do Rails instala as gems em `/usr/local/bundle` (`BUNDLE_PATH`). Não copie o exemplo sem ajustar e medir.

Cache externo em CI, no formato da página de backends de cache [Docker] (`<registry>` e `<cache-image>` são do projeto):

```bash
docker buildx build --push -t <registry>/<image> \
  --cache-to type=registry,ref=<registry>/<cache-image>[,parameters...] \
  --cache-from type=registry,ref=<registry>/<cache-image>[,parameters...] .
```

## Como diminuir o tamanho da imagem

- Só o necessário para rodar vai para a imagem final.
  > "leaving behind everything you don't want in the final image"
- Imagem de produção menor que a de build.
  > "another (typically slimmer) image for production"
- Limpe o cache do apt no mesmo `RUN`.
  > "when you clean up the apt cache by removing `/var/lib/apt/lists` it"

No Dockerfile do Rails: `--no-install-recommends`, limpeza do apt e do cache de gems, e compiladores só no estágio `build`. Confira o resultado com `docker image ls`.

## Como diminuir a latência

**Partida do container**

- Bootsnap precompilado acelera o boot (já está no Dockerfile).
  > "Precompile bootsnap code for faster boot times."
- Menos dependências, serviço mais enxuto.
  > "Minimize the number and size of dependencies to build a lean service."
- Cloud Run: instâncias mínimas.
  > "You can configure minimum instances and concurrency to minimize container startup times."
- Cloud Run: startup CPU boost.
  > "You can enable startup CPU boost to temporarily increase CPU allocation"

**Requisições:** `jemalloc`, YJIT e número de threads (seção Memória e CPU); registry na mesma região (seção Nuvem). Meça P50, P95 e P99 antes e depois.

## Checklist de produção

1. Multi-stage com imagem `slim`.
2. `.dockerignore` sem chaves, logs e arquivos de desenvolvimento.
3. Usuário não root.
4. Segredos fora da imagem.
5. `jemalloc`, YJIT, `WEB_CONCURRENCY` e threads ajustados com medição.
6. Logs em stdout e tratamento de `SIGTERM`.
7. Tag única por build.
8. Reconstrução periódica com `--pull`.

## Dockerfile de produção (gerado pelo Rails)

```dockerfile
# syntax=docker/dockerfile:1
# check=error=true

# This Dockerfile is designed for production, not development. Use with Kamal or build'n'run by hand:
# docker build -t demo .
# docker run -d -p 80:80 -e RAILS_MASTER_KEY=<value from config/master.key> --name demo demo

# For a containerized dev environment, see Dev Containers: https://guides.rubyonrails.org/getting_started_with_devcontainer.html

# Make sure RUBY_VERSION matches the Ruby version in .ruby-version
ARG RUBY_VERSION=4.0.0
FROM docker.io/library/ruby:$RUBY_VERSION-slim AS base

# Rails app lives here
WORKDIR /rails

# Install base packages
RUN apt-get update -qq && \
    apt-get install --no-install-recommends -y curl libjemalloc2 libvips postgresql-client && \
    ln -s /usr/lib/$(uname -m)-linux-gnu/libjemalloc.so.2 /usr/local/lib/libjemalloc.so && \
    rm -rf /var/lib/apt/lists /var/cache/apt/archives

# Set production environment variables and enable jemalloc for reduced memory usage and latency.
ENV RAILS_ENV="production" \
    BUNDLE_DEPLOYMENT="1" \
    BUNDLE_PATH="/usr/local/bundle" \
    BUNDLE_WITHOUT="development" \
    LD_PRELOAD="/usr/local/lib/libjemalloc.so"

# Throw-away build stage to reduce size of final image
FROM base AS build

# Install packages needed to build gems
RUN apt-get update -qq && \
    apt-get install --no-install-recommends -y build-essential git libpq-dev libvips libyaml-dev pkg-config && \
    rm -rf /var/lib/apt/lists /var/cache/apt/archives

# Install application gems
COPY vendor/* ./vendor/
COPY Gemfile Gemfile.lock ./

RUN bundle install && \
    rm -rf ~/.bundle/ "${BUNDLE_PATH}"/ruby/*/cache "${BUNDLE_PATH}"/ruby/*/bundler/gems/*/.git && \
    # -j 1 disable parallel compilation to avoid a QEMU bug: https://github.com/rails/bootsnap/issues/495
    bundle exec bootsnap precompile -j 1 --gemfile

# Copy application code
COPY . .

# Precompile bootsnap code for faster boot times.
# -j 1 disable parallel compilation to avoid a QEMU bug: https://github.com/rails/bootsnap/issues/495
RUN bundle exec bootsnap precompile -j 1 app/ lib/

# Precompiling assets for production without requiring secret RAILS_MASTER_KEY
RUN SECRET_KEY_BASE_DUMMY=1 ./bin/rails assets:precompile




# Final stage for app image
FROM base

# Run and own only the runtime files as a non-root user for security
RUN groupadd --system --gid 1000 rails && \
    useradd rails --uid 1000 --gid 1000 --create-home --shell /bin/bash
USER 1000:1000

# Copy built artifacts: gems, application
COPY --chown=rails:rails --from=build "${BUNDLE_PATH}" "${BUNDLE_PATH}"
COPY --chown=rails:rails --from=build /rails /rails

# Entrypoint prepares the database.
ENTRYPOINT ["/rails/bin/docker-entrypoint"]

# Start server via Thruster by default, this can be overwritten at runtime
EXPOSE 80
CMD ["./bin/thrust", "./bin/rails", "server"]
```

O que ele faz, conforme o próprio arquivo: imagem base `slim`; estágio de build descartável; `jemalloc`; gems e bootsnap precompilados; assets sem `RAILS_MASTER_KEY`; usuário não root; servidor via Thruster. A versão em `ARG RUBY_VERSION` deve ser a do `.ruby-version`.

### `bin/docker-entrypoint`

```bash
#!/bin/bash -e

# If running the rails server then create or migrate existing database
if [ "${@: -2:1}" == "./bin/rails" ] && [ "${@: -1:1}" == "server" ]; then
  ./bin/rails db:prepare
fi

exec "${@}"
```

### `.dockerignore`

```gitignore
# See https://docs.docker.com/engine/reference/builder/#dockerignore-file for more about ignoring files.

# Ignore git directory.
/.git/
/.gitignore

# Ignore bundler config.
/.bundle

# Ignore all environment files.
/.env*

# Ignore all default key files.
/config/master.key
/config/credentials/*.key

# Ignore all logfiles and tempfiles.
/log/*
/tmp/*
!/log/.keep
!/tmp/.keep

# Ignore pidfiles, but keep the directory.
/tmp/pids/*
!/tmp/pids/.keep

# Ignore storage (uploaded files in development and any SQLite databases).
/storage/*
!/storage/.keep
/tmp/storage/*
!/tmp/storage/.keep

# Ignore assets.
/node_modules/
/app/assets/builds/*
!/app/assets/builds/.keep
/public/assets

# Ignore CI service files.
/.github

# Ignore Kamal files.
/config/deploy*.yml
/.kamal

# Ignore development files
/.devcontainer

# Ignore Docker-related files
/.dockerignore
/Dockerfile*
```

## Desenvolvimento (dev container, gerado pelo Rails)

Guia: `getting_started_with_devcontainer`. O `Dockerfile` de produção não serve para desenvolvimento.

`.devcontainer/Dockerfile`:

```dockerfile
# Make sure RUBY_VERSION matches the Ruby version in .ruby-version
ARG RUBY_VERSION=4.0.0
FROM ghcr.io/rails/devcontainer/images/ruby:$RUBY_VERSION

# Ensure binding is always 0.0.0.0
# Binds the server to all IP addresses of the container, so it can be accessed from outside the container.
ENV BINDING="0.0.0.0"
```

`.devcontainer/compose.yaml` (`demo` é o nome do app):

```yaml
name: "demo"

services:
  rails-app:
    build:
      context: ..
      dockerfile: .devcontainer/Dockerfile

    volumes:
    - ../../demo:/workspaces/demo:cached

    # Overrides default command so things don't shut down after the process ends.
    command: sleep infinity

    # Uncomment the next line to use a non-root user for all processes.
    # user: vscode

    # Use "forwardPorts" in **devcontainer.json** to forward an app port locally.
    # (Adding the "ports" property to this file will not forward from a Codespace.)
    depends_on:
    - selenium
    - postgres

  selenium:
    image: selenium/standalone-chromium
    restart: unless-stopped

  postgres:
    image: postgres:16.1
    restart: unless-stopped
    networks:
    - default
    volumes:
    - postgres-data:/var/lib/postgresql/data
    environment:
        POSTGRES_USER: postgres
        POSTGRES_PASSWORD: postgres

volumes:
  postgres-data:
```

## Docker Compose

### Esperar o banco ficar pronto [Docker]
- Compose não espera o serviço ficar pronto, só em execução.
  > "Compose does not wait until a container is "ready", only until it's running."
- Use `healthcheck` com `condition: service_healthy`.
  > "This specifies that a dependency is expected to be “healthy”"

```yaml
services:
  web:
    build: .
    depends_on:
      db:
        condition: service_healthy
        restart: true
      redis:
        condition: service_started
  redis:
    image: redis
  db:
    image: postgres:18
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $${POSTGRES_USER} -d $${POSTGRES_DB}"]
      interval: 10s
      retries: 5
      start_period: 30s
      timeout: 10s
```

### Produção [Docker]
- Sem volume com o código.
  > "Removing any volume bindings for application code"
- Política de restart.
  > "Specifying a restart policy like"
- Arquivo separado com as diferenças de produção.
  > "consider defining an additional Compose file"

```bash
docker compose -f compose.yaml -f compose.production.yaml up -d
```

### Segredos [Docker]
- Não deixe segredo no Dockerfile nem no código.
  > "shouldn’t be transmitted over a network or stored unencrypted in a Dockerfile"
- Variáveis de ambiente podem vazar em logs.
  > "They can also be printed in logs when debugging errors without your knowledge."
- Segredos montam como arquivo em `/run/secrets/`.
  > "Secrets are mounted as a file in"

### Atualização automática em desenvolvimento [Docker]
- `watch` precisa que o usuário do container possa escrever no destino.
  > "also requires that the container's `USER` can write to the target path"

## Otimização da imagem [Docker]

- Use multi-stage.
  > "Multi-stage builds let you reduce the size of your final image"
- Escolha imagem base pequena.
  > "ensure you choose a minimal base"
- Não instale pacote desnecessário.
  > "Avoid installing extra or unnecessary packages"
- `apt-get update` e `install` no mesmo `RUN`.
  > "Always combine `RUN apt-get update` with `apt-get install` in the same `RUN`"
- Uma responsabilidade por container.
  > "Each container should have only one concern."
- Usuário não root.
  > "If a service can run without privileges, use `USER` to change to a non-root"
- Reconstrua com frequência, com `--pull`.
  > "To keep your images up-to-date and"
- Fixar digest dá repetibilidade, mas desliga correções automáticas.
  > "you're opting out of automated security fixes"

- A página do Docker recomenda Alpine como base.
  > "Docker recommends the Alpine image as it is tightly controlled and small in size"

O Dockerfile gerado pelo Rails usa `slim` (Debian), não Alpine. Mantenha o do Rails, salvo decisão do projeto. [Autor]

## Memória e CPU (custo) [Rails Guides: tuning]

- `jemalloc` é recomendado e já vem no Dockerfile.
  > "it is highly recommended to configure Ruby to use an alternative memory allocator"
- YJIT: recomendado, usando um pouco mais de memória.
  > "it is highly recommended to enable YJIT"
- `WEB_CONCURRENCY` define os processos do Puma; `auto` pode errar em CPU compartilhada.
  > "this setting might be inaccurate on cloud hosts with shared CPUs"
- Threads por processo: padrão 3 (`RAILS_MAX_THREADS`).
  > "In the default generated configuration, it is set to `3`."
- Meça no mesmo tipo de máquina da produção.
  > "You should test on the same type of host that will run in production."

## Nuvem

### AWS (ECS) 
- Um processo de aplicação por container.
  > "Run a single application process within a container."
- A aplicação deve tratar `SIGTERM`.
  > "Make your application handle SIGTERM"
- Logs em stdout e stderr.
  > "Configure containerized applications to write logs to stdout and stderr"
- Tag única por build; `latest` só para teste.
  > "we recommend that you use the latest tag only for testing purposes"
- ARM (Graviton) é suportado; confira a região.
  > "You can run your applications on the platform that's powered by AWS Graviton Processors"

### Google Cloud (Cloud Run)
- A cobrança é por tempo de instância.
  > "Cloud Run pricing is per instance time."
- Ajuste a concorrência com teste de carga para reduzir o tempo cobrado.
  > "The best way to optimize billing is through load testing"
- Concorrência do Cloud Run igual ou menor que a do app.
  > "Set Cloud Run concurrency for your service equal or less than any code-level"
- Ajuste memória junto com a concorrência.
  > "when you adjust concurrency up or down, make sure you adjust your memory limit"
- Instâncias mínimas reduzem o tempo de partida.
  > "You can configure minimum instances and concurrency to minimize container startup times."
- No Cloud Run o tamanho da imagem não afeta a partida.
  > "the size of your container image does not affect container startup times"

### Azure (Container Registry)
- Registry na mesma região do deploy reduz latência e custo.
  > "Create your container registry in the same Azure region in which you deploy"
- Há custo de saída de rede entre datacenters.
  > "adds network egress fees"
- Imagem menor melhora o pull.
  > "Minimize the sizes of your images by removing unnecessary layers"

Estas páginas não dizem quanto se economiza. Não prometa valores; para custo, meça e consulte a calculadora do provedor. Para outros serviços (EKS, GKE, AKS, App Service), consulte a documentação deles.

## Revisão

Em cada achado, informe arquivo, linha e fonte.

## Fontes
- Gerador do Rails: https://github.com/rails/rails/tree/8-1-stable/railties/lib/rails/generators/rails/app/templates
- https://guides.rubyonrails.org/tuning_performance_for_deployment.html
- https://guides.rubyonrails.org/getting_started_with_devcontainer.html
- https://docs.docker.com/build/building/best-practices/
- https://docs.docker.com/build/cache/optimize/
- https://docs.docker.com/build/cache/backends/
- https://docs.docker.com/build/building/multi-stage/
- https://docs.docker.com/build/building/multi-platform/
- https://docs.docker.com/compose/how-tos/startup-order/
- https://docs.docker.com/compose/how-tos/production/
- https://docs.docker.com/compose/how-tos/use-secrets/
- https://docs.docker.com/compose/how-tos/file-watch/
- https://docs.aws.amazon.com/AmazonECS/latest/developerguide/container-considerations.html
- https://docs.aws.amazon.com/AmazonECS/latest/developerguide/ecs-arm64.html
- https://docs.cloud.google.com/run/docs/tips/general
- https://learn.microsoft.com/en-us/azure/container-registry/container-registry-best-practices
