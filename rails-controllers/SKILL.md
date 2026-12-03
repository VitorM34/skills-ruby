---
name: rails-controllers
description: Implementar e revisar controllers em Ruby on Rails (app/controllers, ações REST, rotas com resources, strong parameters, callbacks, rescue_from, render e redirect, segurança). Use sempre que a tarefa criar, alterar ou revisar um controller, uma action, um endpoint ou uma rota Rails. Baseada nos Rails Guides e no scaffold oficial (Rails 8.1).
---

# Controllers em Rails

A linguagem Ruby não define controllers; a referência é a documentação do Ruby on Rails 8.1.

Esta skill tem só duas coisas: as **regras do autor** e o que está na **documentação oficial**, com o trecho original. Não acrescente padrão que não esteja em uma delas. Se a dúvida não estiver coberta, consulte a documentação; se ela não tratar do assunto, diga isso ao usuário.

## Regras do autor (não vêm da documentação)

1. Método não passa de 10 linhas.
2. Controller não tem regra de negócio.
3. Controller não tem rate limit. Atenção: o Rails oferece `rate_limit` e o guia de segurança o usa; aqui vale a regra do autor.
4. Actions seguem REST.

## Papel do controller

- Recebe a requisição, busca ou salva dados pelo model e gera a resposta.
  > "the controller will receive the request, fetch or save data from a" (action_controller_overview.md)
- O model é a camada de dados e regra de negócio.
  > "the system responsible for representing data and business logic" (active_record_basics.md)

## Nome, herança e visibilidade

- Nome do recurso no plural.
  > "Rails favors making the resource in the controller's name plural." (action_controller_overview.md)
- Herda de `ApplicationController`.
  > "All controllers inherit from `ApplicationController`" (action_controller_overview.md)
- Actions são públicas.
  > "Controller actions should be `public`" (action_controller_overview.md)
- Métodos auxiliares são `private` ou `protected`.
  > "It is also best practice to lower the visibility of helper methods" (action_controller_overview.md)

## REST e rotas

- `resources` cria as sete rotas: `index`, `show`, `new`, `create`, `edit`, `update`, `destroy`.
  > "creates seven different routes in your application" (routing.md)
- Aninhe recursos em um nível apenas.
  > "The general rule of thumb is to only nest resources 1 level deep." (routing.md)
- Muitas actions extras podem indicar outro recurso.
  > "ask yourself whether you're disguising the presence of another resource." (routing.md)
- GET e os demais verbos devem ser usados apropriadamente.
  > "use GET and POST appropriately" (security.md)

## Parâmetros

- Parâmetro precisa ser permitido antes de atribuição em massa.
  > "parameters cannot be used in Active Model mass assignments until they have been" (action_controller_overview.md)
- Encapsule os parâmetros permitidos em método privado.
  > "Using a private method to encapsulate the permitted parameters is a good" (action_controller_overview.md)
- `expect` com formato inválido responde 400.
  > "`expect` will raise an error and return a 400 Bad Request response." (action_controller_overview.md)
- Cuidado com `expect(x: {})`.
  > "Extreme care should be taken when calling `expect` with an empty" (action_controller_overview.md)
- Cuidado com `permit!`.
  > "Extreme care should be taken when using `permit!`" (action_controller_overview.md)

## Render e redirect

- Apenas um `render` ou `redirect` por caminho de código.
  > "make sure that you have only one call to `render` or `redirect` in a single code path." (layouts_and_rendering.md)
- Não passe entrada do usuário direto para `redirect_to`.
  > "passing user input directly into `redirect_to` is considered dangerous" (security.md)

## Erros

- `rescue_from` trata exceções específicas no controller e nas subclasses.
  > "You can catch specific errors and do something different with them" (action_controller_advanced_topics.md)
- Não use `rescue_from` com `Exception` ou `StandardError`.
  > "Using `rescue_from` with `Exception` or `StandardError` would cause" (action_controller_advanced_topics.md)
- Algumas exceções só podem ser capturadas no `ApplicationController`.
  > "Certain exceptions are only rescuable from the `ApplicationController`" (action_controller_advanced_topics.md)

## Segurança e sessão

- Busque o registro considerando o que o usuário pode acessar (ex.: `@current_user.projects.find(params[:id])`).
  > "query the user's access rights, too" (security.md)
- Todo parâmetro vindo do usuário pode ter sido manipulado.
  > "no user input data is secure, until proven otherwise" (security.md)
- Não guarde objetos complexos na sessão.
  > "You should especially avoid storing complex objects" (action_controller_overview.md)
- Cuidado ao usar dado do cliente para localizar arquivo.
  > "Be careful when using data coming from the client" (action_controller_advanced_topics.md)

## Código oficial (scaffold, API)

Saída do gerador do Rails para um recurso `Article` com `title` e `body`:

```ruby
class ArticlesController < ApplicationController
  before_action :set_article, only: %i[ show update destroy ]

  # GET /articles
  def index
    @articles = Article.all

    render json: @articles
  end

  # GET /articles/1
  def show
    render json: @article
  end

  # POST /articles
  def create
    @article = Article.new(article_params)

    if @article.save
      render json: @article, status: :created, location: @article
    else
      render json: @article.errors, status: :unprocessable_content
    end
  end

  # PATCH/PUT /articles/1
  def update
    if @article.update(article_params)
      render json: @article
    else
      render json: @article.errors, status: :unprocessable_content
    end
  end

  # DELETE /articles/1
  def destroy
    @article.destroy!
  end

  private
    # Use callbacks to share common setup or constraints between actions.
    def set_article
      @article = Article.find(params.expect(:id))
    end

    # Only allow a list of trusted parameters through.
    def article_params
      params.expect(article: [ :title, :body ])
    end
end
```

O scaffold é ponto de partida: `Article.find` não filtra por usuário (ver Segurança) e `render json: @article` devolve os atributos do registro.

Em apps HTML, o scaffold usa `redirect_to ... notice:` no sucesso, `render :new` / `render :edit` com `status: :unprocessable_content` na falha e `status: :see_other` no redirect de `update` e `destroy`.

## Service e passagem de objetos

Os Rails Guides **não definem** service object. Para criar, chamar ou revisar um service (o que passar, o que ele devolve), use a skill `rails-services`, que identifica a fonte de cada regra. Se o projeto já tem uma convenção, ela vale.

## Revisão

Confira cada item das regras do autor e das seções acima. Em cada achado, diga se vem de regra do autor ou da documentação (com o arquivo).

## Fontes
Arquivos citados: https://github.com/rails/rails/tree/8-1-stable/guides/source (publicados em https://guides.rubyonrails.org)
Scaffold: https://github.com/rails/rails/tree/8-1-stable/railties/lib/rails/generators/rails/scaffold_controller/templates
