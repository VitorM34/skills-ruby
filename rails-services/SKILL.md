---
name: rails-services
description: Criar, revisar e refatorar services em Rails (app/services, service objects, execute, ServiceResponse, regra de negócio que envolve vários models, SOLID, clean code). Use sempre que a tarefa criar ou alterar um service, tirar lógica de um controller ou job, ou orquestrar uma operação de negócio.
---

# Services em Rails

**Não existe padrão oficial.** Os Rails Guides não definem service object. Esta skill adota fontes publicadas e identifica cada uma:

| Marca | Fonte | O que é |
|---|---|---|
| [GitLab] | Guia de desenvolvimento do GitLab | Convenção de uma empresa, usada aqui para a montagem do service |
| [Style] | Ruby Style Guide (RuboCop) | Guia da comunidade, para clean code |
| [SOLID] | Robert C. Martin, "Solid Relevance" | Princípios |
| [37signals] | "Vanilla Rails is plenty" | Opinião contrária a criar services por padrão |
| [Autor] | Regra do autor desta skill | |

Se o projeto já tem uma convenção de service, ela vale mais que a [GitLab]. Não acrescente padrão fora destas fontes.

## Regras [Autor]

1. Seguir SOLID e clean code.
2. Controller não tem regra de negócio.

## Quando criar

- [GitLab] Service coordena mudanças entre models:
  > "Service classes represent operations that coordinates changes between models"
- [GitLab] Sem mudança de estado, não é service (pode ser finder ou value object):
  > "When an object makes no changes to the state of the application, then it's not a service."
- [GitLab] Sem operação, não precisa de service (entidade, value object ou policy):
  > "When there is no operation, there is no need to execute a service."
- [37signals] Não crie service só para implementar uma action; CRUD simples vai direto ao model:
  > "we don’t default to create services, actions, commands, or interactors to implement controller actions."

## Como montar [GitLab]

- Fica em `app/services`:
  > "Everything that resides in `app/services`."
- O model sobre o qual se age é o primeiro argumento posicional do `initialize`:
  > "Should be first positional"
- Ação feita por um usuário recebe `current_user:`:
  > "the initializer must have the `current_user:` keyword argument."
- Demais dados em keyword arguments explícitos:
  > "the explicit keyword arguments are recommended."
- Um único método público de instância, `execute`, sem argumentos:
  > "The service class should implements a single public instance method `#execute`"
  > "The `#execute` method takes no arguments. All required data is passed into initializer."
- Retorno, quando houver, por um objeto de resposta:
  > "should returns its result via [`ServiceResponse`](#serviceresponse) object."
- Falha com `reason`, que o controller traduz em status HTTP:
  > "Error responses can also specify the failure `reason`"
- Worker/job não tem regra de negócio; chama um service:
  > "Keep business logic out of workers."

- O service não chama serializer; quem apresenta a resposta é o controller. Na tabela de reuso do GitLab, "Service class" tem "No" para serializers e presenters. Ver a skill `rails-serializers`.

[Rails] `app/services/users/signup.rb` define `Users::Signup`; a pasta é carregada automaticamente.

## Clean code [Style]

- > "Avoid methods longer than 10 LOC (lines of code)."
- > "Avoid parameter lists longer than three or four parameters."
- > "Put required keyword arguments before optional keyword arguments."
- > "Use keyword arguments when passing a boolean argument to a method."
- > "Do not mutate parameters unless that is the purpose of the method."
- > "Don't suppress exceptions."
- > "Don't use exceptions for flow of control."
- > "Don't raise `Exception`."
- > "Prefer the use of exceptions from the standard library over introducing new exception classes."
- Métodos que retornam booleano terminam em `?`:
  > "The names of predicate methods (methods that return a boolean value) should end in a question mark"
- Prefira duck typing a herança:
  > "over inheritance."

## SOLID [SOLID]

| Princípio | Enunciado original |
|---|---|
| S | "Gather together the things that change for the same reasons. Separate things that change for different reasons." |
| O | "A Module should be open for extension but closed for modification." |
| L | "A program that uses an interface must not be confused by an implementation of that interface." |
| I | "Keep interfaces small so that users don’t end up depending on things they don’t need." |
| D | "Depend in the direction of abstraction. High level modules should not depend upon low level details." |

## Exemplo

Montado para esta skill a partir das regras [GitLab]; não é cópia de nenhuma fonte. O `ServiceResponse` do GitLab é uma classe deles: se o projeto não tiver um equivalente, este é uma versão reduzida, com a mesma assinatura de `success` e `error` nos argumentos usados aqui. O exemplo não valida autorização (ver Autorização).

```ruby
# app/services/service_response.rb
ServiceResponse = Data.define(:status, :message, :reason, :payload) do
  def self.success(message: nil, payload: {}) = new(status: :success, message:, reason: nil, payload:)
  def self.error(message:, reason: nil, payload: {}) = new(status: :error, message:, reason:, payload:)
  def success? = status == :success
end
```

```ruby
# app/services/orders/cancel_service.rb
module Orders
  class CancelService
    def initialize(order, current_user:)
      @order = order
      @current_user = current_user
    end

    def execute
      return already_shipped if order.shipped?

      cancel
      ServiceResponse.success(payload: { order: order })
    end

    private
      attr_reader :order, :current_user

      def already_shipped
        ServiceResponse.error(message: "Pedido já enviado", reason: :already_shipped)
      end

      def cancel
        order.transaction do
          order.update!(status: :cancelled, cancelled_by: current_user)
          order.restock!
        end
      end
  end
end
```

```ruby
# app/controllers/orders/cancellations_controller.rb
module Orders
  class CancellationsController < ApplicationController
    def create
      order = current_user.orders.find(params.expect(:order_id))
      response = CancelService.new(order, current_user: current_user).execute

      head response.success? ? :no_content : :unprocessable_content
    end
  end
end
```

## Autorização

O guia do GitLab manda o service validar a autorização do usuário. Isso depende de como o projeto organiza as permissões (policies): siga o projeto e, se não estiver claro, pergunte.

## Revisão

Em cada achado, informe arquivo, linha, regra e a marca da fonte.

## Fontes
- https://docs.gitlab.com/development/reusing_abstractions/
- https://github.com/rubocop/ruby-style-guide
- https://blog.cleancoder.com/uncle-bob/2020/10/18/Solid-Relevance.html
- https://dev.37signals.com/vanilla-rails-is-plenty/
- https://guides.rubyonrails.org/autoloading_and_reloading_constants.html
