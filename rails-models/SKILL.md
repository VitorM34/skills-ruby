---
name: rails-models
description: Implementar e revisar models em Ruby on Rails (app/models, ApplicationRecord, Active Record, convenções de nome, validações, associações, callbacks, scopes, enums, consultas, N+1, SQL injection). Use sempre que a tarefa criar, alterar ou revisar um model, uma validação, uma associação, um callback, um scope ou uma consulta Active Record. Baseada nos Rails Guides (Rails 8.1).
---

# Models em Rails

A referência é a documentação do Ruby on Rails 8.1 (Rails Guides). Cada regra traz o trecho original e o arquivo de origem.

Não acrescente padrão que não esteja aqui. Se a dúvida não estiver coberta, consulte a documentação; se ela não tratar do assunto, diga isso ao usuário.

## Regras do autor (não vêm dos Rails Guides)

1. Método não passa de 10 linhas.
2. O model não viola os princípios SOLID (seção abaixo).
3. O model é responsável por: regras de negócio e cálculos, comunicação direta com o banco e gestão dos dados, associações e callbacks.
4. Depende do tipo de validação: validação de dados pode ficar no model; autorização (quem pode acessar ou fazer algo no aplicativo) nunca fica no model; é assunto de policies, que terão skill própria.


## Papel do model

- O model representa dados e regra de negócio.
  > "the system responsible for representing data and business logic" (active_record_basics.md)
- Herda de `ApplicationRecord`.
  > "`ApplicationRecord` is the base class for all Active Record models in your app." (active_record_basics.md)

```ruby
class Book < ApplicationRecord
end
```

## SOLID

Os Rails Guides consultados não tratam de SOLID. Os enunciados abaixo são de Robert C. Martin, no artigo "Solid Relevance".

| Princípio | Enunciado original |
|---|---|
| S (Single Responsibility) | "Gather together the things that change for the same reasons. Separate things that change for different reasons." |
| O (Open-Closed) | "A Module should be open for extension but closed for modification." |
| L (Liskov Substitution) | "A program that uses an interface must not be confused by an implementation of that interface." |
| I (Interface Segregation) | "Keep interfaces small so that users don’t end up depending on things they don’t need." |
| D (Dependency Inversion) | "Depend in the direction of abstraction. High level modules should not depend upon low level details." |

O Active Record reúne dados, acesso ao banco e lógica de domínio na mesma classe. Se uma mudança parecer exigir quebrar um princípio, avise o usuário em vez de decidir sozinho.

## Convenções de nome e esquema

- Classe no singular, tabela no plural.
  > "is the model class, singular with the first letter of each word" (active_record_basics.md)
- Chave estrangeira no padrão `order_id`.
  > "`singularized_table_name_id`" (active_record_basics.md)
- Não use colunas reservadas (como `type`) para outro fim.
  > "Steer clear of reserved keywords when naming your table" (active_record_basics.md)

## Regras de negócio e cálculos

- Objetos Active Record têm dados e comportamento.
  > "Active Record objects carry both data and behavior." (active_record_basics.md)
- O padrão inclui lógica de domínio sobre os dados.
  > "adds domain logic to" (active_record_basics.md)
- Cálculos agregados no banco evitam instanciar models.
  > "Calculating results in the database will generally be more" (active_record_querying.md)

## Banco de dados e gestão dos dados

- O model fornece criação, leitura, atualização e exclusão.
  > "Active Record automatically creates methods" (active_record_basics.md)
- Lock otimista detecta alteração concorrente (coluna `lock_version`).
  > "Optimistic locking allows multiple users to access the same record for edits," (active_record_querying.md)
- Lock pessimista usa o banco, normalmente dentro de transação.
  > "are usually wrapped inside a" (active_record_querying.md)

## Antes de validar: o que está sendo validado?

| O que se quer garantir | Onde |
|---|---|
| O dado é válido (presença, formato, unicidade...) | Validação no model |
| Integridade garantida pelo banco (ex.: unicidade) | Constraint ou índice no banco |
| Este usuário pode ver ou fazer isto | Fora do model: policy (skill própria) |

## Dados: model e banco

- Validações servem para só salvar dado válido.
  > "Validations are used to ensure that only valid data is saved into your database." (active_record_validations.md)
- Constraints no banco podem ser úteis, por exemplo quando outras aplicações usam o banco.
  > "it may be a good idea to use some constraints at the database level." (active_record_validations.md)

## Validações

- Validar no model é o recomendado na maioria dos casos.
  > "Rails recommends using model-level validations in most circumstances" (active_record_validations.md)
- Há métodos que pulam validação; use com cautela.
  > "The following methods skip validations" (active_record_validations.md)
- `validate: false` pede cautela.
  > "This technique should be used with caution." (active_record_validations.md)
- A validação de unicidade precisa de índice único no banco.
  > "you must create a unique index on that column in your" (active_record_validations.md)
- Não use `validates_associated` nos dois lados.
  > "Don't use `validates_associated` on both ends of your associations." (active_record_validations.md)
- Em regex, `\A` e `\z` marcam início e fim da string.
  > "Use `\A` and `\z` to match the start and end of the string" (active_record_validations.md)

```ruby
class Holiday < ApplicationRecord
  validates :name, uniqueness: { scope: :year,
    message: "should happen once per year" }
end
```

## Validações customizadas e erros

- Quando os helpers não bastam, escreva validadores ou métodos próprios.
  > "When the built-in validations are not enough for your needs" (active_record_validations.md)
- Validador customizado herda de `ActiveModel::Validator`.
  > "Custom validators are classes that inherit from" (active_record_validations.md)
- `errors` é o ponto de partida para inspecionar erros.
  > "method is the starting point through which you can drill down" (active_record_validations.md)

## Associações

- `belongs_to` usa o nome no singular.
  > "A `belongs_to` association _must_ use the singular term." (association_basics.md)
- `belongs_to` já valida a presença.
  > "By default `belongs_to` validates the presence of the associated record" (association_basics.md)
- `has_many` usa o nome no plural.
  > "model is pluralized when declaring a `has_many` association." (association_basics.md)
- O Rails não cria a coluna da chave estrangeira; defina na migration.
  > "Rails does not create foreign key columns for you." (association_basics.md)
- Para atributos extras na tabela de junção, use `has_many :through`.
  > "you should use a `has_many :through` association instead of" (association_basics.md)
- Não use `:dependent` em `belongs_to` ligado a um `has_many`.
  > "You should not specify this option on a `belongs_to` association that" (association_basics.md)

## Relacionamentos avançados

- `belongs_to`: o model tem a chave estrangeira.
  > "This association indicates that the current model contains the" (association_basics.md)
- `has_one`: o model é o pai na relação.
  > "This association indicates that the current model is the parent in" (association_basics.md)
- `has_many :through` permite validações, callbacks e atributos no model de junção.
  > "flexible and allows you to add validations, callbacks, and extra attributes to" (association_basics.md)
- Associação polimórfica: pertencer a vários models por uma associação.
  > "allow a model to belong to multiple other" (association_basics.md)
- STI guarda vários models em uma tabela.
  > "to be stored in a single database table." (association_basics.md)
- Delegated types resolvem o inchaço de tabela do STI.
  > "problem of table bloat via" (association_basics.md)

## Callbacks

- Callbacks disparam lógica antes ou depois de mudança de estado.
  > "Callbacks allow you to trigger logic before or after a change to an object" (active_record_callbacks.md)
- Podem ser condicionais com `:if` e `:unless`.
  > "We can do this using the `:if` and `:unless` options" (active_record_callbacks.md)
- Callback reutilizável pode virar uma classe própria.
  > "encapsulate the callback methods, so they can be reused." (active_record_callbacks.md)
- Métodos de callback são privados.
  > "It is considered good practice to declare callback methods as private." (active_record_callbacks.md)
- Não chame `save`, `update` ou similares dentro de callback.
  > "Refrain from using methods like `update`, `save`" (active_record_callbacks.md)
- Para interromper a cadeia, `throw :abort`.
  > "you should use `throw :abort` to intentionally halt the" (active_record_callbacks.md)
- `after_commit` e `after_rollback` servem para sistemas fora da transação.
  > "useful when your Active Record models need to interact with external systems" (active_record_callbacks.md)
- `before_destroy` vem antes de associações com `dependent: :destroy`.
  > "it should be placed before" (active_record_callbacks.md)
- Métodos que pulam callbacks pedem cautela.
  > "important business rules and application logic in callbacks that you do not want" (active_record_callbacks.md)

## Consultas, scopes e enums

- Corpo de scope retorna relação ou `nil`.
  > "scope bodies should return an `ActiveRecord::Relation` or `nil`" (active_record_querying.md)
- Enum restringe o atributo a uma lista de valores.
  > "restrict the value of an attribute to a predefined" (active_record_querying.md)
- Evite N+1 carregando as associações antes.
  > "Active Record lets you specify in advance all the associations that are going to" (active_record_querying.md)
- Prefira `includes`.
  > "Prefer using [`includes`][]" (active_record_querying.md)
- Para muitos registros, processe em lotes.
  > "consider using the batch processing methods" (active_record_querying.md)
- Não monte condição concatenando string.
  > "Building your own conditions as pure strings can leave you vulnerable" (active_record_querying.md)
- `find_or_create_by` não é atômico.
  > "`find_or_create_by` is not atomic and can have race conditions." (active_record_querying.md)

```ruby
Book.where("title = ?", params[:title])
```

## Default scope

- `default_scope` aplica um escopo no próprio model; `unscoped` o remove.
  > "This method removes all scoping and will do a normal query on the table." (active_record_querying.md)
- Ele também vale ao criar registros (argumentos em `Hash`), não ao atualizar.
  > "The `default_scope` is also applied while creating/building a record when the" (active_record_querying.md)

```ruby
class Book < ApplicationRecord
  default_scope { where(out_of_print: false) }
end
```

## Senha, normalização e criptografia

- `has_secure_password` guarda a senha com hash `bcrypt` (coluna `password_digest`, gem `bcrypt`).
  > "takes care of storing a hashed password" (security.md)
- Ele não valida tamanho mínimo nem complexidade; valide você.
  > "it doesn't validate the minimum length or the complexity of the password" (security.md)
- `encrypts` declara atributos criptografados no banco (exige configurar as chaves).
  > "declare which attributes should be encrypted" (active_record_encryption.md)

```ruby
class User < ApplicationRecord
  has_secure_password
  has_many :sessions, dependent: :destroy

  normalizes :email_address, with: -> e { e.strip.downcase }
end
```

## Transações

- A cadeia de callbacks já roda dentro de uma transação.
  > "The whole callback chain is wrapped in a transaction." (active_record_callbacks.md)
- Numa transação, ou todas as operações dão certo ou nenhuma.
  > "either all operations within the transaction are" (active_record_migrations.md)

```ruby
PictureFile.transaction do
  picture_file_1.destroy
  picture_file_2.save!
end
```

## Atualização em massa e rastreio de mudanças

- `update_all` não executa callbacks nem validações.
  > "bulk **without callbacks or" (active_record_basics.md)
- Dirty tracking mostra o que mudou antes de salvar.
  > "is useful for tracking changes made to model attributes before they are saved." (active_model_basics.md)

## strict_loading e counter_cache

- `strict_loading` gera erro quando uma associação seria carregada sob demanda.
  > "To make sure no associations are lazy loaded you can enable" (active_record_querying.md)
- `counter_cache` guarda a contagem; declare no `belongs_to` e crie a coluna no outro model.
  > "the actual column must be added to the _associated_" (association_basics.md)

```ruby
class Book < ApplicationRecord
  belongs_to :author, counter_cache: true
end

class Author < ApplicationRecord
  has_many :books
end
```

## Model completo

Exemplo montado para esta skill, juntando recursos documentados acima; não é cópia da documentação. Use só o que o caso pedir.

```ruby
class Author < ApplicationRecord
  has_secure_password

  has_many :books, dependent: :destroy

  encrypts :phone
  normalizes :email, with: -> email { email.strip.downcase }

  validates :email, presence: true, uniqueness: true
  validates :password, length: { minimum: 12 }, allow_nil: true
end
```

```ruby
class Book < ApplicationRecord
  belongs_to :author, counter_cache: true

  enum :status, { draft: 0, published: 1 }

  validates :title, presence: true
  validates :price, numericality: { greater_than_or_equal_to: 0 }

  scope :cheaper_than, ->(value) { where(price: ...value) }

  before_validation :strip_title
  after_commit :log_publication, if: :saved_change_to_status?

  def self.archive_drafts
    draft.update_all(archived: true) # pula validações e callbacks
  end

  def discounted_price(percentage)
    price - (price * percentage / 100)
  end

  private
    def strip_title
      self.title = title&.strip
    end

    def log_publication
      Rails.logger.info("Book #{id}: #{status}")
    end
end
```

O banco precisa de índice único em `authors.email` além das colunas usadas, como `password_digest`, `books_count` e `archived`; `encrypts` exige as chaves configuradas.

## Revisão

Confira as regras do autor e cada item acima. Em cada achado, informe arquivo, linha e o arquivo do guia que sustenta a regra. O que não estiver coberto não é violação.

## Fontes
SOLID: https://blog.cleancoder.com/uncle-bob/2020/10/18/Solid-Relevance.html
https://github.com/rails/rails/tree/8-1-stable/guides/source (publicados em https://guides.rubyonrails.org)
