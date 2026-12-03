---
name: rails-serializers
description: Criar e revisar serializers em Rails e a montagem de respostas JSON (app/serializers, render json, as_json, serializable_hash, Jbuilder, exposição de campos sensíveis, N+1). Use sempre que a tarefa montar ou alterar uma resposta JSON, ou quando a apresentação de dados precisar sair do controller ou do model.
---

# Serializers em Rails

| Marca | Fonte |
|---|---|
| [Rails] | Rails Guides 8.1 |
| [GitLab] | README de `app/serializers` do GitLab (convenção de uma empresa) |
| [Autor] | Regra do autor desta skill |

Os Rails Guides não definem uma classe de serializer. Use a biblioteca e o padrão que o projeto já tem; se não houver, pergunte antes de adicionar uma gem.

## Regra [Autor]

Quando a apresentação dos dados for abstraída, ela vai para um serializer.

## O que o Rails oferece [Rails]

- `render json:` converte o objeto:
  > "If you use the `:json` option, `render` will automatically call `to_json` for you."
- `serializable_hash` aceita `:only`, `:except`, `:methods` e `:include`:
  > "Valid options for `serializable_hash` include"
- Jbuilder monta JSON com templates `.json.jbuilder`:
  > "`Jbuilder` is a gem that's maintained by the Rails team and included in the"

```ruby
render json: @product
```

```ruby
json.name("Alex")
json.email("alex@example.com")
```

## Por que usar um serializer [GitLab]

- > "it helps to prevent exposure of a sensitive data stored in the database"
- > "it makes it easier to test what should and should not be exposed"
- > "it makes it easier to reuse serialization entities that are building blocks"
- > "it makes it easier to move complexity from controllers to easily testable"

## Como montar [GitLab]

O GitLab usa a gem `grape-entity` e uma classe base própria (`BaseSerializer`). Os exemplos abaixo dependem delas e servem de referência de estrutura.

- Fica em `app/serializers`:
  > "In order to effectively implement a serializer it is necessary to create a new"
- É usado no controller:
  > "Serializers are typically used in controllers to build a JSON response"

```ruby
class MyResourceSerializer < BaseSerializer
  entity MyResourceEntity
end
```

```ruby
class PipelineSerializer < BaseSerializer
  entity Ci::PipelineEntity

  def represent_details(resource)
    represent(resource, only: [:details])
  end

  def represent_status(resource)
    represent(resource, only: [:status])
  end
end
```

```ruby
def index
  format.json do
    render json: MyResourceSerializer
      .new(current_user: @current_user)
      .represent_details(@project.resources)
  end
end
```

## Boas práticas [GitLab]

- > "Do not invoke a serializer from within a serialization entity."
- > "Avoid passing `only` and `except` from the controller."
- > "Use `ActiveRecord::Relation` where possible"
- > "Write tests checking for N+1 queries."
- > "Write tests that check if only necessary data is exposed."
- > "Write tests that check if no sensitive data is exposed."
- Passe contexto extra só quando necessário:
  > "Please avoid passing an additional context that is not"
- Services não usam serializers (tabela de reuso do GitLab).

## Fontes
- https://guides.rubyonrails.org/layouts_and_rendering.html
- https://guides.rubyonrails.org/active_model_basics.html
- https://guides.rubyonrails.org/action_view_overview.html
- https://gitlab.com/gitlab-org/gitlab/-/blob/master/app/serializers/README.md
- https://docs.gitlab.com/development/reusing_abstractions/
