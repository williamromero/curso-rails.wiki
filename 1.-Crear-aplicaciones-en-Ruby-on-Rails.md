### 1. PASOS PARA INICIAR APLICACIÓN

Crear aplicación:
```
rails new curso-rails -d mysql
```

Luego de crear la aplicación, ingresar a la carpeta
```shell
bundle install
```

Antes de iniciar la aplicación, agregamos nuestra contraseña de MYSQL ó POSTGRESQL para que inicie la aplicación.
```yml
  # app/config/database.yml

  # Ingresar contraseña de gestor de base de datos.
  password: 1234 
```

Luego, corremos el próximo comando para crear la base de datos, correr las migraciones iniciales y correr las semillas de información que se crearon.
```shell
rails db:create && rails db:migrate && rails db:seed
```

Luego de ello, se puede correr la aplicación con el siguiente comando:
```
  rails s
```