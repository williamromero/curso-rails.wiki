Ya que hemos visto lo que puede hacer el generador **scaffold**, es oportuno conocer que Rails nos brinda otros generadores con los que se pueden generar los modelos, controloadores u otros de forma individual.
Si colocamos el siguiente comando, podemos ver que otras cosas podemos generar:
```shell
  rails generate
```

Y obtendremos lo siguiente:
```shell
  Usage: rails generate GENERATOR [args] [options]

  General options:
    -h, [--help]     # Print generator's options and usage
    -p, [--pretend]  # Run but do not make any changes
    -f, [--force]    # Overwrite files that already exist
    -s, [--skip]     # Skip files that already exist
    -q, [--quiet]    # Suppress status output

  Please choose a generator below.

  Rails:
    application_record
    assets
    benchmark
    channel
    controller
    generator
    helper
    integration_test
    jbuilder
    job
    mailbox
    mailer
    migration
    model
    resource
    scaffold
    scaffold_controller
    system_test
    task

  ActiveRecord:
    active_record:application_record

  RackProfiler:
    rack_profiler:install

  TestUnit:
    test_unit:channel
    test_unit:generator
    test_unit:install
    test_unit:mailbox
    test_unit:plugin

```

#### 1. Generador de Controladores
Por ejemplo, si necesitamos crear únicamente un controlador, sin vistas ni modelo, podremos utilizar el siguiente comando. Para definir el nombre de los controladores, siempre generarlos en **PLURAL**:

```ruby
  # rails generate controller [NAME in plural][actions names]
  rails generate controller CreditCards principal payment
```

Y automáticamente se generará el **controlador**, las rutas, las pruebas y los assets.

```
  create  app/controllers/credit_cards_controller.rb
    route  get 'credit_cards/principal'
          get 'credit_cards/payment'

  invoke  erb
  create    app/views/credit_cards
  create    app/views/credit_cards/principal.html.erb
  create    app/views/credit_cards/payment.html.erb
  invoke  test_unit
  create    test/controllers/credit_cards_controller_test.rb
  invoke  helper
  create    app/helpers/credit_cards_helper.rb
  invoke    test_unit
  invoke  assets
  invoke    scss
  create      app/assets/stylesheets/credit_cards.scss
```
#### 1. Generador de Modelos
Si deseamos crear un modelo, podemos utilizar el comando:

```ruby
  # rails generate model NAME [field[:type][:index] field[:type][:index]] [options]
  rails generate model CreditCard no_card:string owner:string provider:string
```

Y el generador creará la clase de migración, que nos permitirá crear la tabla **credit_cards**:

```shell
  invoke  active_record
  create    db/migrate/20220525170350_create_credit_cards.rb
  create    app/models/credit_card.rb
  invoke    test_unit
  create      test/models/credit_card_test.rb
  create      test/fixtures/credit_cards.yml
```

Luego, para que la tabla nueva sea creada, tenemos que correr las migraciones que existan pendientes en nuestro proyecto. Para listarlas, necesitamos utilizar el siguiente comando:

```
  rails db:migrate:status

  database: curso_rails_dev

  Status   Migration ID    Migration Name
  --------------------------------------------------
    up     20220525144025  ********** NO FILE **********
    down    20220525155708  Create products
    down    20220525170350  Create credit cards
```

Si tenemos migraciones en **down**, significa que debemos de correr las migraciones antes de inicializar nuestra aplicación:

```shell
  rails db:migrate

== 20220525155708 CreateProducts: migrating ===================================
-- create_table(:products)
  -> 0.0937s
== 20220525155708 CreateProducts: migrated (0.0938s) ==========================

== 20220525170350 CreateCreditCards: migrating ================================
-- create_table(:credit_cards)
  -> 0.0315s
== 20220525170350 CreateCreditCards: migrated (0.0316s) =======================
```