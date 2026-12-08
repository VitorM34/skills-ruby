<p align="center">
  <img src="assets/ruby_readme.png" alt="Ruby Skills for AI Agents" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Ruby-CC342D?style=for-the-badge&logo=ruby&logoColor=white" alt="Ruby">
  <img src="https://img.shields.io/badge/Rails-8.1-D30001?style=for-the-badge&logo=rubyonrails&logoColor=white" alt="Rails 8.1">
  <img src="https://img.shields.io/badge/Claude_Code-Skills-D97757?style=for-the-badge&logo=claude&logoColor=white" alt="Claude Code Skills">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/skills-11-CC342D?style=flat-square" alt="11 skills">
  <img src="https://img.shields.io/badge/foco-back--end-111111?style=flat-square" alt="Foco em back-end">
  <img src="https://img.shields.io/badge/autorização-Pundit-8A1C1C?style=flat-square" alt="Pundit">
  <img src="https://img.shields.io/badge/idioma-pt--BR-009C3B?style=flat-square" alt="Português do Brasil">
</p>

# Ruby Skills for AI Agents

Skills para o Claude Code implementar e revisar projetos **Ruby on Rails** no back-end, com padrões baseados em documentação e em regras definidas pelo autor.

## Sumário

- [Skills](#skills)
- [Instalação](#instalação)
- [Como usar](#como-usar)
- [Princípios](#princípios)
- [Estrutura](#estrutura)

## Skills

| Skill | Para quê | Base principal |
|---|---|---|
| [`rails-controllers`](rails-controllers/SKILL.md) | Controllers, rotas REST, parâmetros, erros | Rails Guides |
| [`rails-models`](rails-models/SKILL.md) | Validações, associações, callbacks, consultas | Rails Guides, SOLID |
| [`rails-policies`](rails-policies/SKILL.md) | Autorização, scopes, permissões, testes | Pundit 2.5.2 |
| [`rails-migrations`](rails-migrations/SKILL.md) | Esquema, rollback, schema, seeds | Rails Guides |
| [`rails-services`](rails-services/SKILL.md) | Montagem de services, clean code, SOLID | GitLab, Ruby Style Guide |
| [`rails-serializers`](rails-serializers/SKILL.md) | Serializers e respostas JSON | Rails Guides, GitLab |
| [`rails-docker`](rails-docker/SKILL.md) | Dockerfile, Compose, otimização e nuvem | Rails, Docker, AWS, Google, Azure |
| [`rails-redis`](rails-redis/SKILL.md) | Redis: cache store, Action Cable, cliente, segurança e operação | Rails Guides, redis-rb, Redis |
| [`rails-jobs`](rails-jobs/SKILL.md) | Jobs: Active Job, Solid Queue, Sidekiq, idempotência e operação | Rails Guides, Solid Queue, Sidekiq, GitLab |
| [`rails-ci-cd`](rails-ci-cd/SKILL.md) | CI/CD: GitHub Actions, cache, segurança do pipeline, Dependabot e deploy com Kamal | Rails Guides, GitHub Docs, setup-ruby, Kamal, Brakeman |
| [`rails-authentication`](rails-authentication/SKILL.md) | Autenticação: gerador do Rails 8, sessões, senha, reset, rate limit e token de API | Rails Guides, código do Rails 8.1, OWASP |

## Instalação

Na pasta do repositório, para **todos os projetos** (`~/.claude/skills`):

```bash
./install.sh
```

Para **um projeto só** (`<projeto>/.claude/skills`):

```bash
./install.sh /caminho/do/projeto
```

O script cria links simbólicos, então mudanças nas skills valem sem reinstalar. Depois, reinicie a sessão do Claude Code.

## Como usar

Chame pelo nome:

```text
/rails-controllers revise o OrdersController
```

Ou peça normalmente; o Claude escolhe a skill pela descrição:

```text
Crie uma migration que adiciona status aos pedidos
```

## Princípios

- **Fonte identificada:** as regras vêm de documentação, guias publicados ou do autor. Nem tudo é oficial: onde o Rails não define um padrão (como em services), a skill diz qual fonte adotou.
- **O projeto vem primeiro:** o que muda de um projeto para outro (papéis, bibliotecas, versões) é verificado no código ou perguntado.
- **Cada assunto na sua skill:** controller, model, policy e os demais não se misturam.

## Estrutura

```text
.
├── assets/               # capa do README
├── rails-authentication/
├── rails-ci-cd/
├── rails-controllers/
├── rails-docker/
├── rails-jobs/
├── rails-migrations/
├── rails-models/
├── rails-policies/
├── rails-redis/
├── rails-serializers/
├── rails-services/       # cada pasta tem um SKILL.md
├── install.sh
└── README.md
```
