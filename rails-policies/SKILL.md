---
name: rails-policies
description: Implementar e revisar autorização com Pundit em Rails (app/policies, ApplicationPolicy, authorize, policy_scope, verify_authorized, permitted_attributes, namespaces, pundit_user, testes de policy). Use sempre que a tarefa envolver permissão de quem pode ver ou fazer algo, criar ou revisar uma policy, ou proteger uma action. Baseada no README oficial do Pundit 2.5.2.
---

# Policies com Pundit

Fonte: README oficial da gem, versão 2.5.2. Os trechos entre aspas e os blocos de código são cópias dele. Confira a versão no `Gemfile.lock`: o README da branch `main` já descreve recursos ainda não lançados na 2.5.2.

Não acrescente padrão que não esteja aqui. Se a documentação não tratar do assunto, diga isso ao usuário.

## Regras do autor (não vêm do Pundit)

1. Autorização nunca fica no model; fica em policies.
2. Policies são um assunto separado das skills de controller e de model.

## Instalação

Se o projeto não usa Pundit, pergunte antes de adicionar.

```sh
bundle add pundit
```

```ruby
class ApplicationController < ActionController::Base
  include Pundit::Authorization
end
```

```sh
rails g pundit:install
```

## A policy

- Fica em `app/policies`.
  > "We suggest that you put"
- É uma classe Ruby comum.
  > "this is a plain Ruby class."
- Tem o nome do model com sufixo `Policy`.
  > "The class has the same name as some kind of model class, only suffixed"
- O primeiro argumento é o usuário.
  > "The first argument is a user."
- O método de consulta normalmente corresponde à action.
  > "Usually, this will map to the name of a particular controller action."
- Herde da `ApplicationPolicy`; nela o objeto se chama `record`.
  > "In the generated `ApplicationPolicy`, the model object is called `record`."

```ruby
class PostPolicy
  attr_reader :user, :post

  def initialize(user, post)
    @user = user
    @post = post
  end

  def update?
    user.admin? || !post.published?
  end
end
```

```ruby
class PostPolicy < ApplicationPolicy
  def update?
    user.admin? or not record.published?
  end
end
```

Gerar uma policy:

```sh
rails g pundit:policy post
```

## Permissões: usuário comum, admin e super admin

O Pundit não define papéis (roles) nem "super admin": o README e o código da gem 2.5.2 consultados não trazem esse conceito. A permissão é o retorno `true`/`false` de cada método da policy, perguntando ao objeto do usuário. Os exemplos oficiais usam `user.admin?`. Os papéis não são fixos: dependem de cada projeto (regra do autor).

### Antes de escrever uma policy

1. Procure no projeto como os papéis já existem: model do usuário, `db/schema.rb`, `app/policies` e testes. Se estiver definido, siga.
2. Se não estiver, pergunte ao usuário: quais papéis existem, o que cada um pode ver e fazer, e onde o papel fica guardado.
3. Não crie papel (nem "super admin") por conta própria. O que não foi liberado continua negado.

O guia de segurança do Rails sugere papéis para a área administrativa:
> "You could _introduce roles_ for the admin interface to limit the possibilities of the attacker."

### Base: tudo negado por padrão

`ApplicationPolicy` criada por `rails g pundit:install` (2.5.2). Cada policy libera só o que precisa:

```ruby
# frozen_string_literal: true

class ApplicationPolicy
  attr_reader :user, :record

  def initialize(user, record)
    @user = user
    @record = record
  end

  def index?
    false
  end

  def show?
    false
  end

  def create?
    false
  end

  def new?
    create?
  end

  def update?
    false
  end

  def edit?
    update?
  end

  def destroy?
    false
  end

  class Scope
    def initialize(user, scope)
      @user = user
      @scope = scope
    end

    def resolve
      raise NoMethodError, "You must define #resolve in #{self.class}"
    end

    private

    attr_reader :user, :scope
  end
end
```

### Admin e usuário comum (exemplo do README)

- `update?`: admin sempre; os demais só se o post não estiver publicado.
- `Scope`: admin vê todos; os demais só os publicados.

O código está na seção Scopes. Área administrativa separada: seção Namespaces.

## `authorize` no controller

- Infere a policy pelo registro e o método pelo nome da action.
  > "The authorize method automatically infers that `Post` will have a matching"
- Devolve o próprio objeto recebido.
  > "`authorize` returns the instance passed to it"

```ruby
def update
  @post = Post.find(params[:id])
  authorize @post
  if @post.update(post_params)
    redirect_to @post
  else
    render :edit
  end
end
```

```ruby
def publish
  @post = Post.find(params[:id])
  authorize @post, :update?
  @post.publish!
  redirect_to @post
end
```

```ruby
def create
  @publication = find_publication # assume this method returns any model that behaves like a publication
  # @publication.class => Post
  authorize @publication, policy_class: PublicationPolicy
  @publication.publish!
  redirect_to @publication
end
```

```ruby
def admin_list
  authorize Post # we don't have a particular post to authorize
  # Rest of controller action
end
```

```ruby
def show
  @user = authorize User.find(params[:id])
end

# return the record even for namespaced policies
def show
  @user = authorize [:admin, User.find(params[:id])]
end
```

Na view:

```erb
<% if policy(@post).update? %>
  <%= link_to "Edit post", edit_post_path(@post) %>
<% end %>
```

## Scopes (listagens)

- Defina a classe `Scope` dentro da policy para listar o que o usuário pode acessar.
  > "you are expected to"
- `resolve` retorna algo iterável, em geral uma relação.
  > "Instances of this class respond to the method `resolve`"

```ruby
class PostPolicy < ApplicationPolicy
  class Scope < ApplicationPolicy::Scope
    def resolve
      if user.admin?
        scope.all
      else
        scope.where(published: true)
      end
    end
  end

  def update?
    user.admin? or not record.published?
  end
end
```

```ruby
def index
  @posts = policy_scope(Post)
end

def show
  @post = policy_scope(Post).find(params[:id])
end
```

## Garantir que a autorização foi chamada

- `verify_authorized` e `verify_policy_scoped` ajudam a não esquecer; não são mecanismo de segurança.
  > "It is not some kind of"
- Para pular a verificação: `skip_authorization` e `skip_policy_scope`.
  > "bypassing `verify_policy_scoped`, use `skip_policy_scope`."

```ruby
class ApplicationController < ActionController::Base
  include Pundit::Authorization
  after_action :verify_pundit_authorization

  def verify_pundit_authorization
    if action_name == "index"
      verify_policy_scoped
    else
      verify_authorized
    end
  end
end
```

```ruby
def show
  record = Record.find_by(attribute: "value")
  if record.present?
    authorize record
  else
    skip_authorization
  end
end
```

## Acesso negado

- O Pundit levanta `Pundit::NotAuthorizedError`; trate com `rescue_from` no `ApplicationController`.
  > "Pundit raises a `Pundit::NotAuthorizedError` you can"

```ruby
class ApplicationController < ActionController::Base
  include Pundit::Authorization

  rescue_from Pundit::NotAuthorizedError, with: :user_not_authorized

  private

  def user_not_authorized
    flash[:alert] = "You are not authorized to perform this action."
    redirect_back_or_to(root_path)
  end
end
```

Ou responder 403 globalmente, em `application.rb`:

```ruby
config.action_dispatch.rescue_responses["Pundit::NotAuthorizedError"] = :forbidden
```

Mensagens por policy com I18n:

```ruby
class ApplicationController < ActionController::Base
 rescue_from Pundit::NotAuthorizedError, with: :user_not_authorized

 private

 def user_not_authorized(exception)
   policy_name = exception.policy.class.to_s.underscore

   flash[:error] = t "#{policy_name}.#{exception.query}", scope: "pundit", default: :default
   redirect_back_or_to(root_path)
 end
end
```

```yaml
en:
 pundit:
   default: 'You cannot perform this action.'
   post_policy:
     update?: 'You cannot edit this post!'
     create?: 'You cannot create posts!'
```

## Sistemas fechados (só logados)

- Defina um filtro que redireciona não autenticados; como segunda defesa, a `ApplicationPolicy` pode levantar erro.
  > "As a secondary defence"

```ruby
class ApplicationPolicy
  def initialize(user, record)
    raise Pundit::NotAuthorizedError, "must be logged in" unless user
    @user   = user
    @record = record
  end

  class Scope
    attr_reader :user, :scope

    def initialize(user, scope)
      raise Pundit::NotAuthorizedError, "must be logged in" unless user
      @user = user
      @scope = scope
    end
  end
end
```

## Parâmetros permitidos por usuário

- A policy pode definir quais atributos o usuário pode alterar, com `permitted_attributes`.
  > "control which attributes a user has access to update"

```ruby
# app/policies/post_policy.rb
class PostPolicy < ApplicationPolicy
  def permitted_attributes
    if user.admin? || user.owner_of?(post)
      [:title, :body, :tag_list]
    else
      [:tag_list]
    end
  end
end
```

```ruby
# app/controllers/posts_controller.rb
class PostsController < ApplicationController
  def update
    @post = Post.find(params[:id])
    if @post.update(permitted_attributes(@post))
      redirect_to @post
    else
      render :edit
    end
  end
end
```

Por action:

```ruby
# app/policies/post_policy.rb
class PostPolicy < ApplicationPolicy
  def permitted_attributes_for_create
    [:title, :body]
  end

  def permitted_attributes_for_edit
    [:body]
  end
end
```

Chave de parâmetros diferente:

```ruby
# If you don't want to use require
def pundit_params_for(record)
  params.fetch(PolicyFinder.new(record).param_key, {})
end

# If you are using something like the JSON API spec
def pundit_params_for(_record)
  params.fetch(:data, {}).fetch(:attributes, {})
end
```

## Usuário e contexto

- Se o método não for `current_user`, defina `pundit_user`.
  > "you can define a method in your controller named `pundit_user`."
- Ao trocar de usuário, chame `pundit_reset!`.
  > "Make sure to invoke `pundit_reset!` whenever changing the user."
- O contexto ideal é só usuário e objeto; argumentos extras não são aceitos.
  > "Pundit does not allow you to pass additional arguments to policies"

```ruby
def pundit_user
  Current.user
end
```

```ruby
class ApplicationController
  include Pundit::Authorization

  def switch_user_to(user)
    terminate_session if authenticated?
    start_new_session_for user
    pundit_reset!
  end
end
```

Mais contexto, em casos raros:

```ruby
class UserContext
  attr_reader :user, :ip

  def initialize(user, ip)
    @user = user
    @ip   = ip
  end
end

class ApplicationController
  include Pundit::Authorization

  def pundit_user
    UserContext.new(current_user, request.ip)
  end
end
```

## Casos específicos

### Policy sem model (headless)

```ruby
# app/policies/dashboard_policy.rb
class DashboardPolicy
  attr_reader :user

  # `_record` in this example will be :dashboard
  def initialize(user, _record)
    @user = user
  end

  def show?
    user.admin?
  end
end
```

```ruby
# In controllers
def show
  authorize :dashboard, :show?
  ...
end
```

### Escolher a classe da policy

```ruby
class Post
  def self.policy_class
    PostablePolicy
  end
end
```

### Namespaces

```ruby
authorize(post)                   # => will look for a PostPolicy
authorize([:admin, post])         # => will look for an Admin::PostPolicy
authorize([:foo, :bar, post])     # => will look for a Foo::Bar::PostPolicy

policy_scope(Post)                # => will look for a PostPolicy::Scope
policy_scope([:admin, Post])      # => will look for an Admin::PostPolicy::Scope
policy_scope([:foo, :bar, Post])  # => will look for a Foo::Bar::PostPolicy::Scope
```

```ruby
class AdminController < ApplicationController
  def policy_scope(scope)
    super([:admin, scope])
  end

  def authorize(record, query = nil)
    super([:admin, record], query)
  end
end

class Admin::PostController < AdminController
  def index
    policy_scope(Post)
  end

  def show
    post = authorize Post.find(params[:id])
  end
end
```

### Fora do controller e da view

- Os métodos com `!` levantam exceção se a policy não existir; sem `!`, retornam `nil`.
  > "The bang methods will raise an exception if the policy does not exist"

```ruby
Pundit.policy!(user, post)
Pundit.policy(user, post)

Pundit.policy_scope!(user, Post)
Pundit.policy_scope(user, Post)
```

### NilClassPolicy

```ruby
class NilClassPolicy < ApplicationPolicy
  class Scope < ApplicationPolicy::Scope
    def resolve
      raise Pundit::NotDefinedError, "Cannot scope NilClass"
    end
  end

  def show?
    false # Nobody can see nothing
  end
end
```

### Reuso

- Policies são classes Ruby: use módulos, herança ou `alias_method`.
  > "Encapsulate a set of permissions into a module and include them in multiple policies."

## Testes

- Com RSpec, as specs ficam em `spec/policies`.
  > "Then put your policy specs in `spec/policies`"
- Não há DSL para scopes; teste como classe Ruby.
  > "Pundit does not provide a DSL for testing scopes."

```ruby
require "pundit/rspec"
```

```ruby
describe PostPolicy do
  subject { described_class }

  permissions :update?, :edit? do
    it "denies access if post is published" do
      expect(subject).not_to permit(User.new(admin: false), Post.new(published: true))
    end

    it "grants access if post is published and user is an admin" do
      expect(subject).to permit(User.new(admin: true), Post.new(published: true))
    end

    it "grants access if post is unpublished" do
      expect(subject).to permit(User.new(admin: false), Post.new(published: false))
    end
  end
end
```

Descrição do matcher:

```ruby
# static alternative: Pundit::RSpec::Matchers.description = "permit the user"
Pundit::RSpec::Matchers.description = ->(user, record) do
  "permit user with role #{user.role} to access record with ID #{record.id}"
end
```

Foco: `permissions :show?, :focus do`.

RuboCop RSpec 2.0 ou mais novo:

```yaml
inherit_gem:
  pundit: config/rubocop-rspec.yml
```

## Fontes
https://github.com/varvet/pundit/blob/v2.5.2/README.md
