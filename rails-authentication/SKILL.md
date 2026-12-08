---
name: rails-authentication
description: Implementar, endurecer e revisar autenticação em Ruby on Rails (descobrir quem é o usuário) — gerador de autenticação do Rails 8 (`bin/rails generate authentication`), `has_secure_password`, `authenticate_by`, sessões no banco com cookie assinado, cadastro, política de senha, reset de senha, troca de senha e e-mail, rate limit de login, expiração e revogação de sessões, CSRF, cookies e HTTPS, e autenticação por token Bearer para APIs. Use sempre que a tarefa envolver login, logout, cadastro, senha, sessão, token de acesso ou revisar a segurança do login. Autorização (quem pode fazer o quê) fica em `rails-policies`.
---

# Autenticação em Ruby on Rails

Cada regra traz o trecho original e a fonte. O que não está em documentação está marcado.

| Marca | Fonte |
|---|---|
| `[Rails]` | Rails Guides (`security`, `action_controller_overview`, `api_app`, `active_record_validations`) e o código-fonte das APIs citadas, tag v8.1.4.1 |
| `[OWASP]` | OWASP Cheat Sheet Series: Authentication, Session Management, Password Storage, Forgot Password |
| `[Pundit]` | README do Pundit, tag v2.5.2 |
| `[Gerador]` | O que `bin/rails generate authentication` e `rails new` geram no Rails 8.1.4.1 |
| `[Testado]` | Rodado em dois apps Rails 8.1.4.1 descartáveis (Ruby 4.0.0, SQLite): um com views e outro `--api` |
| `[Autor]` | Código escrito por mim a partir das peças documentadas e testado nos apps descartáveis. Não vem de documentação |
| `[Decisão]` | Escolha minha, com o motivo. Revise antes de adotar |

Fronteiras: quem pode fazer o quê é `rails-policies`; o cache store que o rate limit usa é `rails-redis`; jobs recorrentes (limpeza de sessões) são `rails-jobs`; strong parameters e `rescue_from` em geral são `rails-controllers`; o envio de e-mail do reset segue as regras de mailer do projeto.

## Antes de mexer

1. Veja o que o projeto já usa: `Gemfile.lock` (`devise`, `rodauth`, `sorcery`, `clearance`, `omniauth`, `jwt`, `doorkeeper`, `bcrypt`), `app/controllers/concerns/authentication.rb`, métodos `current_user` ou `Current.user` em `ApplicationController`, `app/models/user.rb`, `app/models/session.rb`, `config/routes.rb`.
2. Veja se o app é web (herda de `ActionController::Base`) ou API (`ActionController::API`), e quem são os clientes: navegador, app mobile, serviço de terceiros. Isso decide cookie ou token (seção "Cookie ou token").
3. Se o projeto já usa Devise, Rodauth ou outra biblioteca, não misture com o gerador do Rails: use a que já está lá e pergunte antes de trocar.
4. Pergunte o que não estiver no código: se existe cadastro público, se haverá MFA, qual o prazo de sessão aceitável, se o e-mail de reset já tem mailer configurado, qual o cache store em produção.
5. Se a tarefa for só revisar, use a seção "Revisão" no final.

## Escopo

Cobre: o gerador do Rails 8, `has_secure_password`, sessões no banco com cookie assinado, token Bearer para API, cadastro, senha, reset, rate limit, expiração e as lacunas do código gerado.

Não cobre, porque não foi pesquisado: Devise, Rodauth, OmniAuth/OAuth/SSO, MFA/passkeys, JWT. Se o pedido for um desses, diga que esta skill não cobre e pergunte como seguir. Não invente.

## Cookie ou token

| Cliente | Mecanismo | Por quê |
|---|---|---|
| Navegador (app com views, Hotwire) | Cookie assinado com o id de uma `Session` no banco (o que o gerador faz) | O navegador envia o cookie sozinho; o gerador entrega tudo pronto |
| App mobile, SPA em outro domínio, serviço | Token `Bearer` no header `Authorization` | Não depende de cookie, então não há CSRF |
| App `--api` | Token `Bearer` | `[Testado]` o gerador não funciona em app `--api` (próxima seção) |

> "Configure your application to start with a more limited set of middleware than normal. Specifically, it will not include any middleware primarily useful for browser applications (like cookies support) by default."

(`[Rails]`, `api_app`.) `[Testado]` Em `rails new --api` seguido de `bin/rails generate authentication`, 11 dos 12 testes gerados dão erro (1 passa): `undefined method 'helper_method' for class ApplicationController`, `undefined local variable or method 'cookies'`, `new_session_path` inexistente (não há views nem a rota `new`). O gerador cria também `app/channels/application_cable/connection.rb`, que lê `cookies.signed[:session_id]`. Em app `--api` use a seção "API com token Bearer".

> "Support for `cookies`, which includes support for signed and encrypted cookies. This requires the cookies middleware."

(`[Rails]`, `api_app`, sobre `ActionController::Cookies`.) Se o cliente for um navegador falando com uma API, o guia ensina a recolocar o middleware de sessão; essa combinação não foi testada aqui.

## O que o gerador cria

> "Starting with version 8.0, Rails comes with a default authentication generator, which provides a solid starting point for securing your application by only allowing access to verified users."

(`[Rails]`, `security`.) Rode `bin/rails generate authentication` e depois `bin/rails db:migrate`. `[Gerador]` e `[Testado]`:

| Arquivo | Papel |
|---|---|
| `app/models/user.rb` | `has_secure_password`, `has_many :sessions`, `normalizes :email_address` |
| `app/models/session.rb` | Uma linha por login: `user`, `ip_address`, `user_agent` |
| `app/models/current.rb` | `Current.session` e `Current.user` |
| `app/controllers/concerns/authentication.rb` | `require_authentication` em todo controller, `allow_unauthenticated_access`, `start_new_session_for`, `terminate_session` |
| `sessions_controller.rb`, `passwords_controller.rb` | Login/logout e reset de senha |
| `app/mailers/passwords_mailer.rb` e views | E-mail do reset |
| `db/migrate/*_create_users.rb` | `email_address` único e `password_digest` |
| `db/migrate/*_create_sessions.rb` | Tabela de sessões |
| `test/test_helpers/session_test_helper.rb` | `sign_in_as(user)` e `sign_out` |
| `ApplicationController` | Recebe `include Authentication` |
| `Gemfile` | Recebe `bcrypt` |

Todo controller passa a exigir login. A página pública precisa dizer isso:

```ruby
class PagesController < ApplicationController
  allow_unauthenticated_access only: :home
end
```

> "There is no code generated that creates new `user` records and allows users to "sign up" in the first place."

(`[Rails]`, `security`.) O cadastro não existe: veja a seção "Cadastro".

## O gerador, peça por peça

O concern, como gerado `[Gerador]`:

```ruby
def find_session_by_cookie
  Session.find_by(id: cookies.signed[:session_id]) if cookies.signed[:session_id]
end

def start_new_session_for(user)
  user.sessions.create!(user_agent: request.user_agent, ip_address: request.remote_ip).tap do |session|
    Current.session = session
    cookies.signed.permanent[:session_id] = { value: session.id, httponly: true, same_site: :lax }
  end
end

def terminate_session
  Current.session.destroy
  cookies.delete(:session_id)
end
```

**O cookie.** `[Testado]` em produção (`force_ssl` ligado), a resposta do login traz:

```
session_id=<valor>; path=/; expires=Sat, 08 Dec 2046 ...; httponly; samesite=lax; secure
```

`signed` assina o valor, então um id adulterado ou sem assinatura é recusado: `[Testado]` cookie `session_id=1` solto e cookie com assinatura alterada deram redirect para o login. O `secure` veio do `force_ssl` do `production.rb` gerado; no ambiente de teste (HTTP) ele não aparece.

> "Sets a "permanent" cookie (which expires in 20 years from now)."

(`[Rails]`, API `ActionDispatch::Cookies`.) O cookie vive 20 anos; quem encerra a sessão é o servidor (seção "Sessões").

> "The `Secure` cookie attribute instructs web browsers to only send the cookie through an encrypted HTTPS (SSL/TLS) connection."

(`[OWASP]`, Session Management.) Para isso `config.force_ssl = true`, que o `production.rb` gerado já traz.

> "Session cookies must explicitly set `SameSite=Strict` (preferred) or `SameSite=Lax`."

(`[OWASP]`.) O gerador usa `same_site: :lax`.

**O logout apaga a linha.** `[Testado]` Depois de `DELETE /session`, a tabela fica sem a sessão e reenviar o cookie antigo dá 302 para o login. Isso importa:

> "deleting a cookie alone does not invalidate a stolen copy of the session ID."

(`[OWASP]`.) Como a validade está no banco, apagar a linha invalida qualquer cópia do cookie.

**`authenticate_by`.**

> "Regardless of whether a record is found, authenticate_by will cryptographically digest the given password attributes. This behavior helps mitigate timing-based enumeration attacks, wherein an attacker can determine if a passworded record exists even without knowing the password."

(`[Rails]`, API `ActiveRecord::SecurePassword`.) `[Testado]` Tempo médio de 6 chamadas, bcrypt custo 12:

| Chamada | Tempo |
|---|---|
| `authenticate_by`, usuário existe, senha errada | 269,5 ms |
| `authenticate_by`, usuário não existe | 250,2 ms |
| `find_by(...)&.authenticate`, usuário existe | 249,6 ms |
| `find_by(...)&.authenticate`, usuário não existe | 6,3 ms |

A forma ingênua entrega se o e-mail existe só pelo tempo da resposta. Use sempre `authenticate_by` no login; nunca `find_by` seguido de `authenticate`.

**`has_secure_password`.**

> "However it doesn't validate the minimum length or the complexity of the password, you need to define validation for those yourself."

(`[Rails]`, `security`.) E o limite de 72 bytes:

> "BCrypt hash function can handle maximum 72 bytes, and if we pass password of length more than 72 bytes it ignores extra characters. Hence need to put a restriction on password length."

(`[Rails]`, API `ActiveModel::SecurePassword`.) `[Testado]` o limite é em **bytes**: 72 caracteres ASCII passam, 73 falham, e 40 caracteres `é` (80 bytes) falham com "Password is too long", sem dizer "bytes". Avise o usuário se o público digitar frases com acentos.

**Senha só como digest.** `[Testado]` a coluna guarda `$2a$12$...` (60 caracteres, custo 12). O log também não mostra a senha nem o e-mail: `Parameters: {"email_address" => "[FILTERED]", "password" => "[FILTERED]"}`, por causa do filtro gerado em `config/initializers/filter_parameter_logging.rb` (`:passw`, `:email`, `:secret`, `:token`, `:_key`, `:crypt`, `:salt` e outros).

> "Rails adds a list of default filters, including `:passw`, `:secret`, and `:token`"

(`[Rails]`, `security`.) Não remova esses filtros e acrescente os campos sensíveis novos do projeto.

**Bcrypt e o OWASP.** `[Decisão]` O OWASP prefere Argon2id e trata bcrypt como legado:

> "password hashing function should only be used for password storage in legacy systems where Argon2 and scrypt are not available."

(`[OWASP]`, Password Storage.) Mas `has_secure_password` só usa bcrypt, e o mesmo guia aceita bcrypt com condições:

> "use a work factor of 10 or more and with a password limit of 72 bytes."

O custo gerado é 12 e o limite de 72 bytes vem do Rails, então as duas condições estão cumpridas. Não troque o algoritmo sem o usuário pedir.

## Lacunas do código gerado

Cada linha foi `[Testado]` no app descartável. Corrija antes de ir a produção.

| # | Lacuna | Evidência | Correção |
|---|---|---|---|
| 1 | O app não tem `root` | `bin/rails test` dá `undefined local variable or method 'root_url'` em `SessionsController` (o gerado redireciona para `root_url`) | Defina `root` em `config/routes.rb` |
| 2 | Sem tamanho mínimo de senha | `User.new(password: "a")` é válido | Validação (seção "Senha") |
| 3 | Sem validação de formato nem de unicidade do e-mail | Só o índice único: o duplicado levanta `ActiveRecord::RecordNotUnique` no `save` | `validates` (seção "Cadastro") |
| 4 | Login sem `password` ou sem `email_address` na requisição | `ArgumentError: One or more password arguments are required` (vira erro 500) | `params.expect` (abaixo) |
| 5 | A sessão do Rails não é renovada no login | O id da sessão do Rails é o mesmo antes e depois | `reset_session` (abaixo) |
| 6 | A sessão nunca expira no servidor | Linha com 1 ano continua autenticando (200) | Expiração (seção "Sessões") |
| 7 | `rate_limit` não limita no ambiente de teste | `config.cache_store = :null_store` no `test.rb` gerado: 13 logins errados seguidos, nenhum bloqueio | Seção "Rate limit" |
| 8 | Cookie persistente e CSRF | O cookie `session_id` continua sendo enviado quando o token CSRF falha | `rescue_from` (abaixo) |
| 9 | Sem cadastro | Nenhuma rota nem controller | Seção "Cadastro" |
| 10 | Pundit não acha o usuário | O gerador usa `Current.user`, não `current_user` | `pundit_user` (veja `rails-policies`) |

**Item 4.** `params.permit(:email_address, :password)` descarta o que não é escalar e `authenticate_by` exige uma chave de cada tipo.

> "if the :user key is not a nested hash with the specified keys, expect will raise an error and return a 400 Bad Request response."

(`[Rails]`, `action_controller_overview`.) `[Testado]` `params.expect(:email_address, :password)` devolve `["a", "b"]` com os dois presentes e levanta `ActionController::ParameterMissing` (400) quando falta um, quando o e-mail vem como array e quando vem como hash.

**Item 5.**

> "It is recommended to use `reset_session` after logging in to avoid session fixation attacks."

(`[Rails]`, `action_controller_overview`.) E o OWASP:

> "The session ID must be renewed or regenerated by the web application after any privilege level change within the associated user session."

(`[OWASP]`.) `reset_session` apaga o que estava na `session`, inclusive `:return_to_after_authenticating`, que o `after_authentication_url` do gerador lê depois de `start_new_session_for`. Por isso o `[Autor]` abaixo lê o valor antes. `[Testado]` o id da sessão do Rails muda no login (de `b28037e5` para `675eeaa1`) e o redirect volta para a página pedida (`/dashboard`).

`SessionsController` final `[Autor]` (junta os itens 4, 5 e o rate limit):

```ruby
class SessionsController < ApplicationController
  allow_unauthenticated_access only: %i[ new create ]
  rate_limit to: 10, within: 3.minutes, only: :create, with: -> { redirect_to new_session_path, alert: "Try again later." }
  rate_limit to: 5, within: 3.minutes, only: :create, by: -> { params[:email_address].to_s.strip.downcase },
             name: "per-account", with: -> { redirect_to new_session_path, alert: "Try again later." }

  def new
  end

  def create
    email_address, password = params.expect(:email_address, :password)

    if user = User.authenticate_by(email_address: email_address, password: password)
      return_to = session[:return_to_after_authenticating]
      reset_session
      start_new_session_for user
      redirect_to return_to || root_url
    else
      redirect_to new_session_path, alert: "Try another email address or password."
    end
  end

  def destroy
    terminate_session
    redirect_to new_session_path, status: :see_other
  end
end
```

**Item 8.**

> "In this case, the cookies will not be cleared and the out of the box CSRF protection will not be effective."

(`[Rails]`, `security`, sobre cookies persistentes.) O guia manda tratar o `InvalidAuthenticityToken`. `[Autor]`, em `ApplicationController`:

```ruby
rescue_from ActionController::InvalidAuthenticityToken do
  resume_session
  terminate_session if Current.session
  redirect_to new_session_path, alert: "Your session has ended. Please sign in again."
end
```

`[Testado]` um `DELETE /session` sem token CSRF encerra a sessão (0 linhas no banco) e redireciona para o login. O `resume_session` é necessário porque a checagem do CSRF roda antes do `require_authentication`. `[Decisão]` isso desloga quem abriu um formulário velho; se o usuário preferir só rejeitar a requisição, tire o `terminate_session`.

CSRF está ligado por padrão:

> "is set to `true`, which is the default for newly created Rails applications."

(`[Rails]`, `security`.) `[Testado]` com a proteção ligada, `POST /session` sem token responde 422. No `test.rb` gerado ela vem desligada (`allow_forgery_protection = false`).

## Cadastro

`[Autor]`, tudo `[Testado]` num app descartável. Modelo:

```ruby
class User < ApplicationRecord
  has_secure_password
  has_many :sessions, dependent: :destroy

  normalizes :email_address, with: ->(e) { e.strip.downcase }

  validates :email_address, presence: true,
                            format: URI::MailTo::EMAIL_REGEXP,
                            uniqueness: true
  validates :password, length: { minimum: 15 }, allow_nil: true
end
```

O formato do e-mail usa o exemplo do próprio guia (`validates :email, format: URI::MailTo::EMAIL_REGEXP`). A unicidade precisa do índice do banco, que o gerador já cria:

> "This validation does not create a uniqueness constraint in the database, so a scenario can occur whereby two different database connections create two records with the same value for a column that you intended to be unique."

(`[Rails]`, `active_record_validations`.) A normalização roda na atribuição e também nas buscas:

> "Declares a normalization for one or more attributes. The normalization is applied when the attribute is assigned or validated."

(`[Rails]`, API `Normalization`; o exemplo da própria API também normaliza o valor de `find_by`.) `[Testado]` `" NEW@Example.com "` é salvo como `new@example.com`, e o login com `"  ONE@EXAMPLE.COM "` entra. `allow_nil: true` em `password` deixa o usuário existente ser atualizado sem informar a senha.

Controller:

```ruby
class UsersController < ApplicationController
  allow_unauthenticated_access only: %i[ new create ]
  rate_limit to: 10, within: 3.minutes, only: :create, with: -> { redirect_to new_user_path, alert: "Try again later." }

  def new
    @user = User.new
  end

  def create
    @user = User.new(params.expect(user: [ :email_address, :password, :password_confirmation ]))

    if @user.save
      reset_session
      start_new_session_for @user
      redirect_to root_path
    else
      render :new, status: :unprocessable_content
    end
  end
end
```

Rota: `resources :users, only: %i[ new create ]`. O formulário usa `form_with model: @user` com `email_field`, `password_field` e `password_field :password_confirmation`.

`[Testado]` cadastro válido: 302 para `/` já logado; e-mail repetido, e-mail inválido, senha curta, confirmação diferente, 80 bytes: 422 com a mensagem do erro; frase com espaços: 302; `user: "x"` e requisição sem parâmetros: 400.

`[Decisão]` Mostrar "Email address has already been taken" no cadastro revela que o e-mail existe. O OWASP trata o cadastro como mais um ponto de enumeração:

> "The account registration feature should also be taken into consideration, and the same approach of a generic error message can be applied regarding the case in which the user exists."

(`[OWASP]`, Authentication.) A alternativa (responder igual e avisar por e-mail) piora a experiência; pergunte ao usuário antes. O limite por IP do `rate_limit` mitiga a enumeração em escala.

## Senha

**Tamanho e regras.** `[Decisão]` O código acima usa 15 caracteres. O OWASP:

> "If MFA is enabled passwords shorter than 8 characters are considered to be weak"

> "If MFA is not enabled passwords shorter than 15 characters are considered to be weak"

(`[OWASP]`, Authentication, citando o NIST SP800-63B.) Sem MFA no app, 15; com MFA, 8. Não imponha composição:

> "There should be no password composition rules limiting the type of characters permitted."

> "Avoid requiring periodic password changes"

(`[OWASP]`.) Sem "precisa de maiúscula e número" e sem expiração periódica de senha.

**Máximo.** O OWASP pede espaço para frases:

> "Maximum password length should be at least 64 characters to allow passphrases"

(`[OWASP]`.) O limite do bcrypt é de 72 **bytes**, e `[Testado]` 40 caracteres acentuados já estouram. `[Decisão]` aceite o limite do Rails e documente; o OWASP cita pré-hash com SHA-2 como alternativa, que o Rails não faz e que esta skill não implementa.

**Senhas vazadas.**

> "Block common and previously breached passwords"

(`[OWASP]`.) O Rails não faz isso. O OWASP aponta o serviço Pwned Passwords. Não foi testado aqui; se o usuário quiser, trate como tarefa à parte.

## Login: força bruta e enumeração

> "Fend them off with rate-limiting, more generic error messages and possibly require to enter a CAPTCHA."

(`[Rails]`, `security`.) O gerador já traz mensagem genérica ("Try another email address or password.") e `rate_limit`.

**Como o `rate_limit` funciona.**

> "By default, rate limits are scoped to the controller's path."

> "Rate limiting relies on a backing ActiveSupport::Cache store and defaults to config.action_controller.cache_store, which itself defaults to the global config.cache_store."

(`[Rails]`, API `ActionController::RateLimiting`.) Consequências `[Testado]`:

- A chave padrão é `request.remote_ip`. `[Testado]` com `memory_store`, o 11º login errado do mesmo IP é barrado, e **o login com a senha certa também** ("Try again later."). Atrás de NAT, um IP compartilhado bloqueia todo mundo.
- No ambiente de teste o store é `null_store`, então o limite nunca dispara (13 tentativas, nenhum bloqueio). Testar o limite exige trocar o store.
- O `production.rb` gerado avisa: "Replace the default in-process memory cache store with a durable alternative." (`[Gerador]`). Com `memory_store`, cada processo Puma conta separado e cada deploy zera a contagem. Confira o `config.cache_store` de produção e use um store compartilhado (`rails-redis`).
- `by:` aceita um lambda. `[Testado]` com `by: -> { params[:email_address].to_s.strip.downcase }` e IPs diferentes por tentativa, a 6ª tentativa no mesmo e-mail é barrada e outro e-mail continua entrando.
- Resposta padrão do bloqueio: `TooManyRequests` (o código-fonte tem `with: -> { raise TooManyRequests }`); o gerado troca por um redirect com alerta.

**Por conta, por IP, e a trava que vira negação de serviço.**

> "The counter of failed logins should be associated with the account itself, rather than the source IP address, in order to prevent an attacker from making login attempts from a large number of different IP addresses."

> "When designing an account lockout system, care must be taken to prevent it from being used to cause a denial of service by locking out other users' accounts."

(`[OWASP]`, Authentication.) Por isso o `SessionsController` acima tem os dois limites. `[Decisão]` Os números `10/3 min` por IP vêm do gerador; `5/3 min` por conta é meu ponto de partida. Um atacante que erra 5 vezes o e-mail da vítima a deixa 3 minutos sem entrar. O OWASP indica uma saída:

> "One way this could be performed is to allow the use of the forgotten password functionality to log in, even if the account is locked out."

O fluxo de reset não passa pelo limite de login, então o usuário legítimo continua com caminho. E no próprio reset:

> "Accounts should not be locked out in response to a forgotten password attack, as this can be used to deny access to users with known usernames."

(`[OWASP]`, Forgot Password.)

**MFA.**

> "Multi-factor authentication (MFA) is by far the best defense against the majority of password-related attacks"

(`[OWASP]`.) Esta skill não implementa MFA; se o usuário pedir, é tarefa nova com pesquisa própria.

## Sessões

O servidor é quem decide a validade, porque o cookie dura 20 anos. Os pontos:

> "Sessions that never expire extend the time-frame for attacks such as cross-site request forgery (CSRF), session hijacking, and session fixation."

> "However the client can edit cookies that are stored in the web browser so expiring sessions on the server is safer."

(`[Rails]`, `security`.) O guia dá a limpeza (`Session.sweep`) e avisa que sem prazo absoluto um atacante mantém a sessão viva:

> "An attacker maintaining a session every five minutes can keep the session alive forever, although you are expiring sessions."

`[Testado]` no gerador a linha de `sessions` nunca recebe `updated_at` depois da criação, então o `sweep` do guia (que olha `updated_at`) derrubaria até quem está ativo. `[Autor]` marque a atividade com limite de escrita, em `find_session_by_cookie`:

```ruby
def find_session_by_cookie
  if cookies.signed[:session_id]
    Session.find_by(id: cookies.signed[:session_id])&.tap { |session| session.touch if session.updated_at < 5.minutes.ago }
  end
end
```

E o modelo:

```ruby
class Session < ApplicationRecord
  belongs_to :user

  IDLE_TIMEOUT = 1.hour
  ABSOLUTE_TIMEOUT = 30.days

  def self.sweep
    where(updated_at: ...IDLE_TIMEOUT.ago).or(where(created_at: ...ABSOLUTE_TIMEOUT.ago)).delete_all
  end
end
```

`[Testado]` uma sessão parada há 2 horas volta a `updated_at` recente com uma requisição; `Session.sweep` apagou 2 (a ociosa e a de 31 dias) e preservou a ativa; sem mudança a cada requisição enquanto a sessão está fresca. Agende `Session.sweep` como job recorrente (`rails-jobs`). Sem o job, as linhas nunca saem.

`[Decisão]` `1.hour` e `30.days` são pontos de partida meus, não recomendação do OWASP. O OWASP:

> "Common idle timeouts ranges are 2-5 minutes for high-value applications and 15-30 minutes for low risk applications."

(`[OWASP]`, Session Management.) Para o absoluto, ele fala em 4 a 8 horas para um app de uso diário de escritório. Um "continuar conectado" de semanas é opção de produto; pergunte ao usuário o prazo e o risco do app antes de fixar.

**Revogar.** `[Testado]` `user.sessions.destroy_all` encerra todos os dispositivos (o reset de senha do gerador faz isso). Para "sair dos outros dispositivos": `user.sessions.where.not(id: Current.session.id).destroy_all`.

**Segredo da assinatura.**

> "cookies, is derived from the `secret_key_base` configuration value."

> "Secrets must be long and random."

> "changing `secret_key_base` will expire currently active sessions and require all users to log in again."

(`[Rails]`, `security`.) A chave que valida o cookie assinado sai da `secret_key_base`: não a deixe em log, repositório ou imagem (`rails-docker`).

## Reset de senha

O fluxo gerado, `[Testado]`:

- `POST /passwords` responde igual para e-mail existente e inexistente (mesmo status, mesmo redirect, mesma mensagem) e só enfileira o e-mail se o usuário existe. Com maiúsculas no e-mail também acha o usuário (`normalizes`).
- O link vale 15 minutos: `password_reset_token_expires_in` devolve 15 minutos; o token com 16 minutos não acha ninguém e com 14 acha.
- Depois da troca da senha o mesmo link deixa de valer, e o `update` do gerador faz `@user.sessions.destroy_all`.

> "A password reset token (valid for 15 minutes by default) is automatically configured when reset_token is set to true"

(`[Rails]`, API.) O que torna o link de uso único é o bloco do token, que usa o sal da senha:

> "The duration becomes part of the token's signature, so changing the value of expires_in will automatically invalidate previously generated tokens."

(`[Rails]`, API `ActiveRecord::TokenFor`.) Para outro prazo: `has_secure_password reset_token: { expires_in: 1.hour }`. O OWASP pede que o token seja de uso único:

> "Single use and expire after an appropriate period."

Os pontos do OWASP que o gerador respeita e os que não:

| Regra `[OWASP]` | No gerador |
|---|---|
| "Return a consistent message for both existent and non-existent accounts." | Cumpre (`[Testado]`) |
| "Ensure that responses return in a consistent amount of time to prevent an attacker enumerating which accounts exist." | O envio vai para um job (`deliver_later`), então a resposta não espera o e-mail. Tempo não foi medido |
| "Implement protections against excessive automated submissions such as rate-limiting on a per-account basis" | `rate_limit` por IP no `create`; por conta não |
| "Don't automatically log the user in" | Cumpre: redireciona para o login |
| "Ask the user if they want to invalidate all of their existing sessions, or invalidate the sessions automatically." | Cumpre: invalida automaticamente |
| "Send the user an email informing them that their password has been reset (do not send the password in the email!)." | **Não faz** |
| "The URL should either be hard-coded, or validated against a list of trusted domains." | `edit_password_url` usa o host de `config.action_mailer.default_url_options`, que o `production.rb` gerado traz como `example.com`: troque pelo domínio real |
| "tag with the no-referrer value" na página do link | **Não faz** |

Não existe "e-mail de aviso de senha trocada" nem a meta tag `no-referrer` no código gerado; a skill não os implementa, só aponta. `[Autor]` Se o usuário quiser o aviso, é um mailer a mais disparado no `update` do `PasswordsController`; não foi testado.

## Trocar senha e e-mail logado

> "require the user to enter the old password when changing it"

> "require the user to enter the password when changing the e-mail address, too"

(`[Rails]`, `security`, "Account Hijacking".) O `has_secure_password` traz o mecanismo:

> "Additionally, a XXX_challenge attribute is created. When set to a value other than nil, it will validate against the currently persisted password."

(`[Rails]`, API.) A pegadinha está no "other than nil". `[Testado]` sem o campo `password_challenge` na requisição a troca passa sem conferir a senha atual; a solução é converter para string, que vira `""` e força a checagem. `[Autor]`:

```ruby
class AccountPasswordsController < ApplicationController
  def update
    user = Current.user
    attrs = params.expect(user: [ :password, :password_confirmation, :password_challenge ])

    # password_challenge nil would skip the check; "" forces it
    if user.update(attrs.merge(password_challenge: attrs[:password_challenge].to_s))
      user.sessions.where.not(id: Current.session.id).destroy_all
      head :no_content
    else
      render plain: user.errors.full_messages.to_sentence, status: :unprocessable_content
    end
  end
end
```

Rota: `resource :account_password, only: :update`. `[Testado]` senha atual errada: 422 "Password challenge is invalid"; certa: 204, outra sessão apagada e a atual mantida; sem o campo: 422. Para trocar o e-mail aplique a mesma regra (exigir a senha atual); não foi implementado nem testado aqui.

## API com token Bearer

Para app `--api` (e para clientes que não são navegador). Não há cookie, então não há CSRF.

O Rails documenta o módulo de token para controllers de API:

> "Support for basic, digest, or token HTTP authentication:"

(`[Rails]`, `api_app`, lista de módulos que se podem incluir; o `ActionController::HttpAuthentication::Token::ControllerMethods` é um deles.) O token vem do `has_secure_token`:

> "SecureRandom::base58 is used to generate at minimum a 24-character unique token, so collisions are highly unlikely."

> "You're encouraged to add a unique index in the database to deal with this even more unlikely scenario."

(`[Rails]`, API `SecureToken`.) `[Autor]`, `[Testado]` num app `--api`. Migração de `sessions`, com `token` e índice único:

```ruby
class CreateSessions < ActiveRecord::Migration[8.1]
  def change
    create_table :sessions do |t|
      t.references :user, null: false, foreign_key: true
      t.string :token, null: false
      t.string :ip_address
      t.string :user_agent

      t.timestamps
    end
    add_index :sessions, :token, unique: true
  end
end
```

```ruby
class Session < ApplicationRecord
  belongs_to :user
  has_secure_token
end
```

`Authentication` para API (substitui o gerado):

```ruby
module Authentication
  extend ActiveSupport::Concern

  included do
    include ActionController::HttpAuthentication::Token::ControllerMethods
    before_action :require_authentication
  end

  class_methods do
    def allow_unauthenticated_access(**options)
      skip_before_action :require_authentication, **options
    end
  end

  private
    def require_authentication
      resume_session || request_http_token_authentication
    end

    def resume_session
      Current.session ||= authenticate_with_http_token { |token, _options| Session.find_by(token: token) }
    end

    def start_new_session_for(user)
      user.sessions.create!(user_agent: request.user_agent, ip_address: request.remote_ip).tap do |session|
        Current.session = session
      end
    end

    def terminate_session
      Current.session.destroy
    end
end
```

```ruby
class SessionsController < ApplicationController
  allow_unauthenticated_access only: :create
  rate_limit to: 10, within: 3.minutes, only: :create

  def create
    email_address, password = params.expect(:email_address, :password)

    if user = User.authenticate_by(email_address: email_address, password: password)
      session = start_new_session_for(user)
      render json: { token: session.token }, status: :created
    else
      render json: { error: "Invalid email address or password" }, status: :unauthorized
    end
  end

  def destroy
    terminate_session
    head :no_content
  end
end
```

Rotas: `resource :session, only: %i[create destroy]`. Mantenha `Current` e `User` como gerados.

`[Testado]`:

| Caso | Resultado |
|---|---|
| Login válido | 201, token com 24 caracteres |
| `GET` com `Authorization: Token token="..."` (via `encode_credentials`) | 200 com o usuário |
| Sem header ou token inválido | 401 com `WWW-Authenticate: Token realm="Application"` |
| Depois do `DELETE /session` | 401 com o mesmo token |
| Senha errada | 401 JSON |
| Sem `password` | 400 |
| Corpo JSON (`as: :json`) | 201 |
| Cookies na resposta | nenhum (`set-cookie` ausente) |

**A busca do token.** O exemplo do Rails compara token fixo em tempo constante:

> "Compare the tokens in a time-constant manner, to mitigate"

(`[Rails]`, API `HttpAuthentication::Token`.) Aqui o token é buscado por `find_by(token:)` no banco; o token tem pelo menos 24 caracteres base58 gerados por `SecureRandom`, então adivinhar é inviável, mas a busca não é comparação em tempo constante.

**Token em claro no banco.** `[Testado]` o token na resposta é igual ao do banco. `[Decisão]` O OWASP aceita com condição:

> "Storing random session tokens verbatim can be acceptable in a tightly controlled session store, but anyone who can read it can reuse unexpired tokens."

(`[OWASP]`, Session Management.) Quem lê a tabela `sessions` (backup, réplica, SQL injection) usa os tokens ainda válidos. Se a ameaça incluir isso, o OWASP manda guardar um verificador de mão única:

> "If read-only disclosure of the store is in your threat model, store a one-way verifier instead."

Isso exige código próprio (guardar o digest, devolver o token só na criação) que não foi escrito nem testado aqui. Pergunte ao usuário.

**Expiração.** O `Session.sweep` da seção "Sessões" vale também para o token; para ociosidade grave `updated_at` do mesmo jeito. Sem expiração o token vale para sempre.

**Reset de senha na API.** O gerador não o cria para `--api`. As peças continuam valendo (`password_reset_token`, `User.find_by_password_reset_token!`, o mailer), mas o link precisa apontar para o front-end, e o `PasswordsController` gerado usa `redirect_to` e views. Não foi implementado nem testado nesse formato.

**Não guarde o token no navegador onde há XSS.**

> "Do not store authentication tokens, session IDs, JWTs, refresh tokens, or any credential in `localStorage` or `sessionStorage`."

(`[OWASP]`.) Se o cliente for uma SPA, esse risco é do cliente; avise.

## Testes que a autenticação merece

O gerador entrega `sign_in_as` e testes de sessão, senha e modelo, que passam depois de definir o `root` (lacuna 1). Para cada mudança desta skill, cubra:

- Login: válido redireciona e cria a sessão; inválido não cria; sem `password` retorna 400.
- Rota protegida sem login redireciona (web) ou retorna 401 (API).
- Logout apaga a linha e o cookie antigo deixa de valer.
- Reset: e-mail inexistente responde igual; token expirado, token já usado e token inválido não trocam a senha; a troca apaga as sessões.
- Cadastro: e-mail duplicado e senha curta falham.
- Trocar senha logado exige a senha atual, inclusive sem o campo.

`[Testado]` Com `minimum: 15` os testes gerados de reset quebram, porque usam `"new"` como senha. Atualize para senhas de 15+ caracteres. A configuração de ambiente de teste (`null_store`, CSRF desligado) esconde o rate limit e o CSRF: para testá-los é preciso trocar o store e ligar `ActionController::Base.allow_forgery_protection` dentro do teste.

## HTTPS, logs e cabeçalhos

- `force_ssl` e `assume_ssl` já vêm ligados no `production.rb` gerado (`[Gerador]`). `[Testado]` com isso o cookie de sessão sai com `secure`.

> "Makes application believe that all requests are arriving over SSL."

(`[Rails]`, `configuring`, `config.assume_ssl`: serve para quando um balanceador termina o TLS.)
- Não registre senha, token nem cookie em log. O filtro gerado cobre os parâmetros de requisição; não imprima o header `Authorization` nem cookies em log próprio.
- Redirecionamento com dado do usuário: o `return_to_after_authenticating` guarda `request.url` do próprio app. Não aceite um `return_to` vindo de parâmetro:

> "As a general rule, passing user input directly into `redirect_to` is considered dangerous."

(`[Rails]`, `security`.)

## O que foi testado e o que não foi

| Item | Situação |
|---|---|
| Gerador em app com views: arquivos, 12 testes gerados (1 erro por falta de `root`) | Testado |
| Gerador em app `--api`: 11 de 12 testes dão erro | Testado |
| Cookie em produção (`secure`, `httponly`, `samesite=lax`, 20 anos) | Testado, via `ActionDispatch::Integration::Session` em `RAILS_ENV=production` |
| Cookie adulterado ou sem assinatura | Testado |
| `authenticate_by` vs `find_by`+`authenticate` (tempo) | Testado, 6 chamadas cada, custo 12, na minha máquina |
| Limites de senha: 1 caractere válido, 72/73 bytes | Testado |
| Reset: 15 min, token reaproveitado, sessões apagadas, resposta igual | Testado |
| Rate limit por IP e por conta com `memory_store` | Testado de forma manual (troca de store dentro do teste); não virou teste permanente |
| `reset_session` no login e retorno ao `return_to` | Testado |
| CSRF 422 e `rescue_from` que encerra a sessão | Testado |
| Cadastro, troca de senha, expiração e `sweep` | Testado |
| API com token (login, uso, logout, 401, 400, sem cookie) | Testado |
| Navegador real, Hotwire/Turbo e formulários | Não testado: só testes de integração (rack) |
| Rate limit com Redis ou Solid Cache em múltiplos processos | Não testado |
| Banco PostgreSQL | Não testado: SQLite |
| E-mail real do reset (SMTP), `deliver_later` com fila de produção | Não testado |
| E-mail de aviso de senha trocada, meta `no-referrer`, troca de e-mail, token de API com digest | Não implementado |
| MFA, OAuth, Devise, JWT, Pwned Passwords | Fora do escopo e não pesquisado |

## Revisão

1. O app é web ou API, e o mecanismo (cookie ou token) combina com o cliente?
2. O projeto já usa Devise ou outra biblioteca? Não misture.
3. Existe `root` e toda página pública tem `allow_unauthenticated_access`?
4. `User` valida formato e unicidade do e-mail e tem tamanho mínimo de senha? Existe o índice único de `email_address`?
5. O login usa `authenticate_by` (nunca `find_by`+`authenticate`) e `params.expect` (400 em vez de 500)?
6. O login faz `reset_session` e preserva o `return_to`?
7. O cookie de sessão sai `httponly`, `secure` (com `force_ssl`) e `same_site` explícito? O `secret_key_base` está fora do repositório?
8. Há prazo de ociosidade e prazo absoluto, e o `Session.sweep` roda como job recorrente?
9. O logout e a troca/reset de senha apagam as sessões no banco?
10. O `rate_limit` do login tem limite por IP e por conta, e o `config.cache_store` de produção é compartilhado entre processos?
11. O reset responde igual para e-mail existente e inexistente, o link expira, é de uso único e usa o domínio real em `default_url_options`?
12. Trocar senha ou e-mail exige a senha atual, inclusive quando o campo `password_challenge` não vem?
13. O CSRF está ligado e o cookie persistente é tratado com `rescue_from InvalidAuthenticityToken`?
14. Em API: token com índice único, 401 com `WWW-Authenticate`, expiração, e a decisão sobre guardar o token em claro registrada?
15. `config.filter_parameters` cobre os campos sensíveis novos e nenhum log imprime senha, token ou cookie?
16. A autorização está em `rails-policies` com `pundit_user` apontando para `Current.user`?

## Fontes

- Rails Guides, tag v8.1.4.1: `security.md` (Authentication, Sessions, CSRF, User Management, Logging), `action_controller_overview.md` (cookies, session, `expect`), `api_app.md`, `active_record_validations.md`.
- Código-fonte do Rails v8.1.4.1: `activemodel/lib/active_model/secure_password.rb`, `activerecord/lib/active_record/secure_password.rb`, `token_for.rb`, `secure_token.rb`, `activemodel/.../attributes/normalization.rb`, `actionpack/.../rate_limiting.rb`, `http_authentication.rb`, `cookies.rb`, e o gerador `railties/lib/rails/generators/rails/authentication`.
- OWASP Cheat Sheet Series: Authentication, Session Management, Password Storage, Forgot Password.
- Pundit v2.5.2, README (`pundit_user` com `Current.user`).
