---
name: rails-migrations
description: Criar e revisar migrations em Rails (db/migrate, create_table, add_column, índices, chaves estrangeiras, change, reversible, up/down, rollback, schema.rb, seeds, migrations de dados). Use sempre que a tarefa alterar o esquema do banco, criar ou revisar uma migration, ou rodar e reverter migrations. Baseada no Rails Guides (8.1).
---

# Migrations em Rails

Fonte: Rails Guides 8.1, "Active Record Migrations". Os trechos entre aspas e os blocos de código são cópias do guia. Use na classe a versão do projeto (`ActiveRecord::Migration[x.y]`).

Não acrescente padrão que não esteja aqui. Se o guia não tratar do assunto, diga isso ao usuário.

## Como montar uma migration

1. Gere o arquivo com `bin/rails generate migration` (ou pelo gerador de model).
2. Revise o arquivo gerado: ele é só um ponto de partida.
3. Escreva em `change`; se não for reversível automaticamente, use `reversible` ou `up`/`down`.
4. Rode com `bin/rails db:migrate` e confira o `db/schema.rb`.
5. Para corrigir antes de commitar: `db:rollback`, edite, rode de novo. Depois de commitada: nova migration.

## Arquivo e nome

- Ficam em `db/migrate`, uma por classe, com timestamp no nome.
  > "Migrations are stored as files in the `db/migrate` directory"
- O nome da classe corresponde ao final do nome do arquivo.
  > "should match the latter part of the file name."

```ruby
# db/migrate/20240502100843_create_products.rb
class CreateProducts < ActiveRecord::Migration[8.1]
  def change
    create_table :products do |t|
      t.string :name
      t.text :description

      t.timestamps
    end
  end
end
```

## Geradores

Adicionar coluna:

```bash
$ bin/rails generate migration AddPartNumberToProducts part_number:string
```

Com índice:

```bash
$ bin/rails generate migration AddPartNumberToProducts part_number:string:index
```

```ruby
class AddPartNumberToProducts < ActiveRecord::Migration[8.1]
  def change
    add_column :products, :part_number, :string
    add_index :products, :part_number
  end
end
```

Remover coluna:

```bash
$ bin/rails generate migration RemovePartNumberFromProducts part_number:string
```

```ruby
class RemovePartNumberFromProducts < ActiveRecord::Migration[8.1]
  def change
    remove_column :products, :part_number, :string
  end
end
```

Referência:

```bash
$ bin/rails generate migration AddUserRefToProducts user:references
```

```ruby
class AddUserRefToProducts < ActiveRecord::Migration[8.1]
  def change
    add_reference :products, :user, null: false, foreign_key: true
  end
end
```

- O arquivo gerado é ponto de partida.
  > "The generated file with its contents is just a starting point"
- Sem tipo informado, a coluna é `string`.
  > "Rails will default to type `string`."

Arquivo vazio:

```bash
$ bin/rails generate migration AddPartNumberToProducts
```

Criar tabela:

```bash
$ bin/rails generate migration CreateProducts name:string part_number:string
```

```ruby
class CreateProducts < ActiveRecord::Migration[8.1]
  def change
    create_table :products do |t|
      t.string :name
      t.string :part_number

      t.timestamps
    end
  end
end
```

Pelo gerador de model:

```bash
$ bin/rails generate model Product name:string description:text
```

Junção:

```bash
$ bin/rails generate migration CreateJoinTableUserProduct user product
```

```ruby
class CreateJoinTableUserProduct < ActiveRecord::Migration[8.1]
  def change
    create_join_table :users, :products do |t|
      # t.index [:user_id, :product_id]
      # t.index [:product_id, :user_id]
    end
  end
end
```

Modificadores na linha de comando (`!` = `NOT NULL`):

```bash
$ bin/rails generate migration AddDetailsToProducts 'price:decimal{5,2}' supplier:references{polymorphic}
```

```ruby
class AddDetailsToProducts < ActiveRecord::Migration[8.1]
  def change
    add_column :products, :price, :decimal, precision: 5, scale: 2
    add_reference :products, :supplier, polymorphic: true
  end
end
```

```bash
$ bin/rails generate migration AddEmailToUsers email:string!
```

```ruby
class AddEmailToUsers < ActiveRecord::Migration[8.1]
  def change
    add_column :users, :email, :string, null: false
  end
end
```

## Criar tabela: opções

```ruby
create_table :products do |t|
  t.string :name
end
```

Associações:

```ruby
create_table :products do |t|
  t.references :category
end
```

```ruby
create_table :taggings do |t|
  t.references :taggable, polymorphic: true
end
```

Índices:

```ruby
create_table :users do |t|
  t.string :name, index: true
  t.string :email, index: { unique: true, name: "unique_emails" }
end
```

Chave primária (renomear, composta ou nenhuma):

```ruby
class CreateUsers < ActiveRecord::Migration[8.1]
  def change
    create_table :users, primary_key: "user_id" do |t|
      t.string :username
      t.string :email
      t.timestamps
    end
  end
end
```

```ruby
class CreateProducts < ActiveRecord::Migration[8.1]
  def change
    create_table :products, primary_key: [:customer_id, :product_sku] do |t|
      t.integer :customer_id
      t.string :product_sku
      t.text :description
    end
  end
end
```

```ruby
class CreateUsers < ActiveRecord::Migration[8.1]
  def change
    create_table :users, id: false do |t|
      t.string :username
      t.string :email
      t.timestamps
    end
  end
end
```

- Tabelas com chave composta exigem arrays em muitos métodos.
  > "require passing array values rather"
- Comentários só são suportados em MySQL e PostgreSQL.
  > "Currently only the MySQL and PostgreSQL adapters support"

```ruby
class AddDetailsToProducts < ActiveRecord::Migration[8.1]
  def change
    add_column :products, :price, :decimal, precision: 8, scale: 2, comment: "The price of the product in USD"
    add_column :products, :stock_quantity, :integer, comment: "The current stock quantity of the product"
  end
end
```

Opções específicas do banco:

```ruby
create_table :products, options: "ENGINE=BLACKHOLE" do |t|
  t.string :name, null: false
end
```

## Alterar tabela e referências

```ruby
change_table :products do |t|
  t.remove :description, :name
  t.string :part_number
  t.index :part_number
  t.rename :upccode, :upc_code
end
```

```ruby
add_reference :users, :role
```

- `add_reference` cria índice, salvo `index: false`.
  > "it creates an index for the `role_id` column, unless it is explicitly"

```ruby
add_reference :users, :role, foreign_key: true
```

```ruby
remove_reference :products, :user, foreign_key: true, index: false
```

```ruby
add_belongs_to :taggings, :taggable, polymorphic: true
```

## Tabelas, junções e colunas

```ruby
create_join_table :products, :categories
```

- Colunas da tabela de junção não aceitam nulo por padrão.
  > "These columns have the option `:null` set to `false` by default"
- Índice não é opção de `add_column`/`change_column`; use `add_index`.
  > "They need to be added separately using `add_index`."
- `default` não pode ser passado na linha de comando.
  > "`default` cannot be specified via command line when generating migrations."
- Default dinâmico (como data) é calculado só quando a migration roda.
  > "calculated the first time (i.e. on the date the migration is applied)"

Modificadores: `comment`, `collation`, `default`, `limit`, `null`, `precision`, `scale`.

```ruby
create_join_table :products, :categories, table_name: :categorization
```

```ruby
create_join_table :products, :categories do |t|
  t.index :product_id
  t.index :category_id
end
```

- A tabela de junção não cria índices por padrão.
  > "which are not created by default"

## Alterar colunas

- `change_column` é irreversível; forneça `reversible`.
  > "The `change_column` command is **irreversible**."
- Passe `from:` e `to:` em `change_column_default` para poder reverter.
  > "would make your migration irreversible."
- Antes de `NOT NULL`, garanta que os registros existentes tenham valor.
  > "to existing records as well, so you need to make sure all existing records have"

```ruby
change_column_default :products, :approved, from: true, to: false
```

```ruby
change_column_null :products, :name, false
```

## Chaves estrangeiras e integridade

- A chave estrangeira garante integridade referencial.
  > "The constraint guarantees that a row in the `authors` table exists"
- Complemente validações e associações com restrições no banco quando apropriado.
  > "it's advisable to complement the AR pattern with database-level"
- Só há suporte a chave estrangeira de uma coluna; composta exige `execute` e `structure.sql`.
  > "Active Record only supports single column foreign keys."

```ruby
add_foreign_key :articles, :authors
```

```ruby
add_foreign_key :articles, :authors, column: :reviewer, primary_key: :email
```

## Reversibilidade

- `change` é a forma principal; o Rails sabe reverter as operações suportadas.
  > "The `change` method is the primary way of writing migrations."
- Para o que não é reversível automaticamente, use `reversible` ou `up`/`down`.
  > "If you need to use any other methods, you should use `reversible` or write the"
- `down` desfaz o `up`; o esquema deve ficar igual.
  > "should be unchanged if you do an `up` followed by a `down`."
- `remove_column` em `change` precisa do tipo e das opções originais.
  > "must supply original type and column options"

```ruby
class ChangeProductsPrice < ActiveRecord::Migration[8.1]
  def change
    reversible do |direction|
      change_table :products do |t|
        direction.up   { t.change :price, :string }
        direction.down { t.change :price, :integer }
      end
    end
  end
end
```

```ruby
class ExampleMigration < ActiveRecord::Migration[8.1]
  def up
    create_table :distributors do |t|
      t.string :zipcode
    end

    # create a distributors view
    execute <<-SQL
      CREATE VIEW distributors_view AS
      SELECT id, zipcode
      FROM distributors;
    SQL

    add_column :users, :address, :string
  end

  def down
    remove_column :users, :address

    execute <<-SQL
      DROP VIEW distributors_view;
    SQL

    drop_table :distributors
  end
end
```

Quando não há como reverter:

```ruby
class IrreversibleMigrationExample < ActiveRecord::Migration[8.1]
  def up
    drop_table :example_table
  end

  def down
    raise ActiveRecord::IrreversibleMigration, "This migration cannot be reverted because it destroys data."
  end
end
```

## Reverter migrations anteriores com `revert`

```ruby
require_relative "20121212123456_example_migration"

class FixupExampleMigration < ActiveRecord::Migration[8.1]
  def change
    revert ExampleMigration

    create_table(:apples) do |t|
      t.string :variety
    end
  end
end
```

```ruby
class DontUseDistributorsViewMigration < ActiveRecord::Migration[8.1]
  def change
    revert do
      # copy-pasted code from ExampleMigration
      create_table :distributors do |t|
        t.string :zipcode
      end

      reversible do |direction|
        direction.up do
          # create a distributors view
          execute <<-SQL
            CREATE VIEW distributors_view AS
            SELECT id, zipcode
            FROM distributors;
          SQL
        end
        direction.down do
          execute <<-SQL
            DROP VIEW distributors_view;
          SQL
        end
      end

      # The rest of the migration was ok
    end
  end
end
```

## SQL e dados

- Alterar dados em migration pede cautela.
  > "Modifying data directly in migrations should be approached with"
- Em geral não é aconselhado fazer migração de dados em arquivos de migration.
  > "it is generally not advised to perform data migrations using migration"

O guia sugere a gem `maintenance_tasks`; pergunte antes de adicionar.

```ruby
class UpdateProductPrices < ActiveRecord::Migration[8.1]
  def up
    execute "UPDATE products SET price = 'free'"
  end

  def down
    execute "UPDATE products SET price = 'original_price' WHERE price = 'free';"
  end
end
```

## Rodar e reverter

```bash
$ bin/rails db:migrate VERSION=20240428000000
```

```bash
$ bin/rails db:rollback
```

```bash
$ bin/rails db:rollback STEP=3
```

```bash
$ bin/rails db:migrate:redo STEP=3
```

Status: `bin/rails db:migrate:status`. `db:migrate` também atualiza o `db/schema.rb`.

- `db:prepare` pode ser chamado várias vezes com segurança.
  > "it can safely be called several times"
- `db:migrate:reset` reexecuta todas as migrations e pode causar divergência de esquema.
  > "can lead to schema drift"

`db:reset` e `db:migrate:reset` reconstroem o banco: peça confirmação ao usuário antes de rodar.

- `db:rollback` desfaz a última migration.
  > "This will rollback the latest migration"
- `db:reset` apaga o banco e o recria a partir do schema.
  > "command will drop the database and set it up again."
- `db:reset` não roda as migrations; pode não ajudar se uma delas não reverte.
  > "`bin/rails db:reset` may not help you."
- `db:prepare` não recarrega seeds já carregados.
  > "task will not try to reload"

Uma migration específica:

```bash
$ bin/rails db:migrate:up VERSION=20240428000000
```

Também existe `db:migrate:down`. Outro ambiente:

```bash
$ bin/rails db:migrate RAILS_ENV=test
```

`db:setup` cria o banco, carrega o schema e os seeds; `db:seed:replant` recarrega os seeds. `VERBOSE=false` silencia a saída; dentro da migration há `suppress_messages`, `say` e `say_with_time`.

## Controle de versão

- O Rails registra o que já rodou na tabela `schema_migrations`.
  > "Rails keeps track of which migrations have been run through the"

## Migrations já existentes

- Não edite migration já commitada; escreva uma nova.
  > "editing existing migrations that have been already committed to"
- Já rodou localmente e não foi commitada: rollback, edite e rode de novo.
  > "You must rollback the migration"

## Transações

- Se o banco não suporta DDL transacional, o que já passou não é revertido.
  > "will not be rolled back. You will have to rollback the changes manually."
- Para consultas que não podem rodar em transação, `disable_ddl_transaction!`.
  > "can turn the automatic transactions off with"

```ruby
class ChangeEnum < ActiveRecord::Migration[8.1]
  disable_ddl_transaction!

  def up
    execute "ALTER TYPE model_size ADD VALUE 'new_value'"
  end
end
```

## Schema e controle de versão

- O banco é a fonte da verdade.
  > "Your database remains the source of truth."
- Commite o arquivo de schema.
  > "recommended that you check your schema file into source control."
- Triggers, sequences e stored procedures exigem formato `:sql`.
  > "you should set the schema format to `:sql`"
- Conflito no schema: rode `bin/rails db:migrate` para regenerar.
  > "To resolve these conflicts run `bin/rails db:migrate` to regenerate the schema"

- Carregar o schema é mais rápido e menos sujeito a erro que reexecutar todo o histórico.
  > "It tends to be faster and less error prone"

## Migrations antigas e de engines

- O schema permite apagar migrations antigas.
  > "makes it possible to delete or prune old migration files."
- Preserve as migrations vindas de engines.
  > "you generally want to preserve migrations coming from engines."

## Seeds

- Código de seed deve ser idempotente.
  > "The code here should be idempotent"

```ruby
["Action", "Comedy", "Drama", "Horror"].each do |genre_name|
  MovieGenre.find_or_create_by!(name: genre_name)
end
```

## UUID

- Avalie os prós e contras antes de usar UUID como chave primária.
  > "it's essential to evaluate the trade-offs"

```ruby
    config.generators do |g|
      g.orm :active_record, primary_key_type: :uuid
    end
```

```ruby
    create_table :posts, id: :uuid do |t|
      t.references :author, type: :uuid, foreign_key: true
      # Other columns...
      t.timestamps
    end
```

## Outros exemplos do guia

Remover chave estrangeira:

```ruby
# let Active Record figure out the column name
remove_foreign_key :accounts, :branches

# remove foreign key for a specific column
remove_foreign_key :accounts, column: :owner_id
```

Junção aceitando nulo:

```ruby
create_join_table :products, :categories, column_options: { null: true }
```

Trocar tipo de coluna (irreversível sozinho):

```ruby
change_column :products, :part_number, :text
```

`belongs_to` em `create_table`:

```ruby
create_table :products do |t|
  t.belongs_to :category
end
```

`reversible` com SQL, dentro de `change`:

```ruby
class ExampleMigration < ActiveRecord::Migration[8.1]
  def change
    create_table :distributors do |t|
      t.string :zipcode
    end

    reversible do |direction|
      direction.up do
        # create a distributors view
        execute <<-SQL
          CREATE VIEW distributors_view AS
          SELECT id, zipcode
          FROM distributors;
        SQL
      end
      direction.down do
        execute <<-SQL
          DROP VIEW distributors_view;
        SQL
      end
    end

    add_column :users, :address, :string
  end
end
```

O mesmo tipo de alteração com `up`/`down`:

```ruby
class ChangeProductsPrice < ActiveRecord::Migration[8.1]
  def up
    change_table :products do |t|
      t.change :price, :string
    end
  end

  def down
    change_table :products do |t|
      t.change :price, :integer
    end
  end
end
```

Mensagens durante a migration:

```ruby
class CreateProducts < ActiveRecord::Migration[8.1]
  def change
    suppress_messages do
      create_table :products do |t|
        t.string :name
        t.text :description
        t.timestamps
      end
    end

    say "Created a table"

    suppress_messages { add_index :products, :name }
    say "and an index!", true

    say_with_time "Waiting for a while" do
      sleep 10
      250
    end
  end
end
```

Tabela com UUID:

```ruby
    class CreateAuthors < ActiveRecord::Migration[8.1]
      def change
        create_table :authors, id: :uuid do |t|
          t.timestamps
        end
      end
    end
```

`add_foreign_key` também aceita `name`, `on_delete`, `if_not_exists`, `validate` e `deferrable`.

Observação: o guia também mostra que migrations podem inserir ou alterar dados, mas em "Data Migrations" diz que em geral não é aconselhado. Na dúvida, pergunte ao usuário.

## Fontes
https://guides.rubyonrails.org/active_record_migrations.html (fonte: https://github.com/rails/rails/blob/8-1-stable/guides/source/active_record_migrations.md)
