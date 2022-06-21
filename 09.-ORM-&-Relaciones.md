### 🙋🏻‍♂️ Creación del modelo USER 💁🏻‍♀️

```ruby
  rails g model User username:string email:string password_digest:text token:text

  # invoke  active_record
  # create    db/migrate/20220613074200_create_users.rb
  # create    app/models/user.rb
  # invoke    rspec
  # create      spec/models/user_spec.rb
  # invoke      factory_bot
  # create        spec/factories/users.rb
```

Nos dirigimos a la migración y realizamos las siguientes modificaciones en los campos **username** e **email** para que nunca puedan estar nulos.

```ruby
# db/migrate/20220613074200_create_users.rb

class CreateUsers < ActiveRecord::Migration[6.1]
  def change
    create_table :users do |t|
      t.string :username, null: false # <= constraints
      t.string :email, null: false # <= constraints
      t.text :password_digest
      t.text :token

      t.timestamps
    end
  end
end
```

Luego, cuando ya hayamos corrido la migración del modelo USER, necesitamos agregar la siguiente línea a nuestro modelo:

```ruby
  # app/models/user.rb

  class User < ApplicationRecord
    has_secure_password
  end
```

### 🔒 Instalación de BCrypt 🔑

Aunque activaremos BCRYPT para hacer el login, no generaremos todo el login hasta que veamos las relaciones entre tablas.
Para los siguientes ejercicios, necesitamos las tablas usuario y carritos de compra, por ello necesitamos crear los modelos de cada una de las clases.

Antes de iniciar, es necesario descomentar la línea del **Gemfile** que haga referencia al paquete **Bcrypt**:
```ruby
  # Gemfile
  gem 'bcrypt', '~> 3.1.7' # Use Active Model has_secure_password
```

Y luego, corremos el **<code>bundler install</code>** para descargar el nuevo paquete al proyecto.


🚨 **IMPORTANTE** 🚨

El método **has_secure_password** nos habilitará los métodos para configurar y autenticarse con BCrypt password. Para realizar la autenticación, requeriremos tener un atributo llamado **XXX_digest**, en donde XXX hará referencia al nombre del atributo que requeriremos al usuario.

Cuando creemos o generemos una nueva instancia de nuestro modelo, deberemos de llamar al campo **password** pero sin el sufijo **_digest**. Para ilustrarnos más al respecto, podrá verlo en el siguiente ejemplo.

```ruby
  user = User.new username: 'William Romero', email: 'wromerovela@gmail.com', password: '1234'
  # => #<User id: nil, username: "William Romero", email: "wromerovela@gmail.com", password_digest: "$2a$12$MsMub8rcfdO2X6Od7O.W0uSKz.xH5H... 

  user.save
  # User Create (0.3ms)  INSERT INTO `users` (`username`, `email`, `password_digest`, `created_at`, `updated_at`) VALUES ('William Romero', 'wromerovela@gmail.com', '$2a$12$MsMub8rcfdO2X6Od7O.W0uSKz.xH5HLydXb0ek.uxeiRKf6cmNWI2', '2022-06-15 04:57:35.156155', '2022-06-15 04:57:35.156155')
  # => true 

  user.password
  # 1234

  user.password_digest
  # => "$2a$12$MsMub8rcfdO2X6Od7O.W0uSKz.xH5HLydXb0ek.uxeiRKf6cmNWI2"  
```

### 🛒 Creación del modelo Shopping Cart 🛒

Antes de realizar la migración, necesitamos saber que para crear una relación entre tablas, nos es necesaria una llave foránea. Esta llave debe de estar establecida en la tabla que pertenece a otra. En este caso, la tabla ShoppingCart pertenece a X usuarios que podrán tener X carritos de compra abiertos. Es por esa razón, que la llave foránea sea declara en el modelo que necesitará poseer la referencia del objeto al que pertenece en referencia. Para establecer una llave foránea en la tabla **ShoppingCart** podemos utilizar la siguiente sintaxis: 

```ruby
  rails g model ShoppingCart 'total:decimal{10,2}' active:boolean user:references

  # invoke  active_record
  # create    db/migrate/20220613075439_create_shopping_carts.rb
  # create    app/models/shopping_cart.rb
  # invoke    rspec
  # create      spec/models/shopping_cart_spec.rb
  # invoke      factory_bot
  # create        spec/factories/shopping_carts.rb
```

Nos dirigimos a la migración y realizamos las siguientes modificaciones en los campos **username** e **email** para que nunca puedan estar nulos.

```ruby
# db/migrate/20220613075439_create_shopping_carts.rb

class CreateShoppingCarts < ActiveRecord::Migration[6.1]
  def change
    create_table :shopping_carts do |t|
      t.decimal    :total, precision: 10, scale: 2, default: 0
      t.references :user, null: false, foreign_key: true
      t.boolean    :active, default: false, null: false

      t.timestamps
    end
  end
end
```

Y luego corremos la migración:
```ruby
  rails db:migrate

 # == 20220613074200 CreateUsers: migrating ======================================
 # -- create_table(:users)
 #    -> 0.0112s
 # == 20220613074200 CreateUsers: migrated (0.0113s) =============================

 # == 20220613075439 CreateShoppingCarts: migrating ==============================
 # -- create_table(:shopping_carts)
 #     -> 0.0520s
 #  == 20220613075439 CreateShoppingCarts: migrated (0.0521s) =====================
```

## 👆🏼 RELACIÓN DE UNO A MUCHOS 🖐🏼

Para crear una relación de **uno a muchos**, necesitamos tener en nuestra estructura, una tabla principal que servirá de referencia para una secundaria, que mediante una llave foránea, poseerá registros que están relacionados con la tabla principal y que como bien dice su nombre, posee muchos elementos.

En el caso del siguiente planteamiento, tenemos el siguiente escenario:

> Un usuario, podrá tener muchos carritos de compra. 

Para resolver esta petición y aduciendo que ya poseemos el modelo **User** en nuestro proyecto, procedemos a crear el modelo **ShoppingCart**. Para crear la relación de uno a muchos sobre el modelo **ShoppingCart**, necesitamos emplear la keyword sintaxis <code>model:references</code> en donde colocaremos el nombre del modelo del cual vendrá la llave foránea y seguido, la palabra references.

```ruby
   rails g model ShoppingCart 'total:decimal{10,2}' active:boolean user:references
```

Esto, si luego corremos la migración, nos brindará el siguiente archivo en la carpeta de modelos:

```ruby
  # app/models/shopping_cart.rb

  class ShoppingCart < ApplicationRecord
    belongs_to :user
  end
```

**belongs_to** 

En términos de base de datos, el siguiente método nos permitirá decir que el modelo ShoppingCart contiene una columna que representa una referencia de la otra tabla. El método de clase <code>belongs_to</code> nos permite realizar la asociación con el otro modelo, tal que cada instancia del modelo declarada (Shopping Cart), pertenezca a **una instancia** del otro modelo (User).
Este método, también nos dará 8 nuevos métodos con los que podremos interactuar con el modelo y el de su referencia.

+ association
+ association=(associate)
+ build_association(attributes = {})
+ create_association(attributes = {})
+ create_association!(attributes = {})
+ reload_association
+ association_changed?
+ association_previously_changed?

Antes de pasar a los ejemplos, debemos de saber que para que la relación entre ambos modelos esté cubierta, también necesitamos agregar un método al modelo principal. El método <code>has_many</code> crea una asociación <code>one-to-many</code> con el otro modelo. En términos de base de datos, esta asociación dice que nuestro modelo secundario tiene una llave foránea que refiere a la instancia de esa clase.

```ruby
  class User < ApplicationRecord
    has_many :shopping_carts
  end
```

El método <code>has_many</code> también nos provee de nuevos métodos. En este caso son 17 los que están relacionados con esta asociación:

+ collection
+ collection<<(object, ...)
+ collection.delete(object, ...)
+ collection.destroy(object, ...)
+ collection=(objects)
+ collection_singular_ids
+ collection_singular_ids=(ids)
+ collection.clear
+ collection.empty?
+ collection.size
+ collection.find(...)
+ collection.where(...)
+ collection.exists?(...)
+ collection.build(attributes = {})
+ collection.create(attributes = {})
+ collection.create!(attributes = {})
+ collection.reload

A continuación, veremos unos ejemplos desde la terminal del proyecto:

```ruby
  user = User.create username: 'Guillermo Vela', email: 'guillevela@gmail.com', password: 'guillevela' 
  # User Create (0.7ms)  INSERT INTO `users` (`username`, `email`, `password_digest`, `created_at`, `updated_at`) VALUES ('Guillermo Vela', 'guillevela@gmail.com', '$2a$12$vHqv0D06PruYxdjceUo7eO7B48MrfrePjBviLMVTz9t7xX0IRg9HW', '2022-06-19 05:40:15.165117', '2022-06-19 05:40:15.165117')
  user.shopping_carts.create active: true
  # => #<ShoppingCart id: 1, total: 0.0, user_id: 2, active: true, created_at: "2022-06-19 06:22:52.661091000 +0000", updated_at: "2022-06-19 06:22:52.661091000 +0000">

  cart = ShoppingCart.create active: false
  # => <ShoppingCart id: nil, total: 0.0, user_id: nil, active: false, created_at: nil, updated_at: nil>
  cart.create_user username: 'Javier Lopez', email: 'jlopez@gmail.com', password: 'jlopez' 
  # INSERT INTO `users` (`username`, `email`, `password_digest`, `created_at`, `updated_at`) VALUES ('Javier Lopez', 'jlopez@gmail.com', '$2a$12$mf2isG6Kk1Qjm5BdQ.FnVuW.IQjUiV1m0aPe6Z7bazf2TmrlmTVP.', '2022-06-19 06:28:04.022666', '2022-06-19 06:28:04.022666')
  cart.save
  # ShoppingCart Create (0.3ms)  INSERT INTO `shopping_carts` (`user_id`, `created_at`, `updated_at`) VALUES (3, '2022-06-19 06:28:58.155253', '2022-06-19 06:28:58.155253')
```


## RELACIÓN DE MUCHOS A MUCHOS
### Creación del modelo LIST ITEMS 

```ruby
  rails g model LineItem quantity:integer product:references shopping_cart:references
```



### Referencias

[BCrypt and the usage of SecurePassword](https://api.rubyonrails.org/classes/ActiveModel/SecurePassword/ClassMethods.html#method-i-has_secure_password)

[BCrypt and the usage of SecurePassword Github](https://github.com/rails/rails/blob/3872bc0e54d32e8bf3a6299b0bfe173d94b072fc/activemodel/lib/active_model/secure_password.rb#L61)

**Búsqueda de métodos**

```ruby
  result = user.methods.map(&:to_s).inject([]) { |memo, mtd| memo << mtd if mtd.include?("shop"); memo }
  # => ["autosave_associated_records_for_shopping_carts", "validate_associated_records_for_shopping_carts", "shopping_carts", "shopping_cart_ids", "shopping_carts=", "shopping_cart_ids="]


  user.methods.map(&:to_s).select {|mthd| mthd.include? "shopping" }
  # => ["autosave_associated_records_for_shopping_carts", "validate_associated_records_for_shopping_carts", "shopping_carts", "shopping_cart_ids", "shopping_carts=", "shopping_cart_ids="]
```