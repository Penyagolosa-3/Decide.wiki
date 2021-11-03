# Guía de resolución de posibles errores
En esta página se recoge las posibles soluciones rápidas a los errores conocidos que se han dado según la implementación en diferentes sistemas, circustancias o situaciones.

## Error al hacer ./manage.py migration
### 1. Comprueba el estado de postgresql
`service postgresql status`
Si el proceso no está corriendo, utiliza
`service postgresql start`

### 2. ¿Has creado el usuario en postgresql?

`sudo su - postgres

psql -c "create user decide with password 'decide'"

psql -c "create database decide owner decide"`

### 3. ¿Tienes el mismo usuario que has creado dentro de las configuraciones?
1. Si no tienes archivo local_settings.py, renombra el archivo local_settings.example.py a local_settings.py
2. Abre este archivo y cambia las ips de los servicios a 127.0.0.1 o a localhost
3. Sustituye en la parte de las configuraciones de la base de datos por:

> DATABASES = {

>     'default': {

>         'ENGINE': 'django.db.backends.postgresql',

>         'NAME': 'postgres',

>         'USER': 'decide',

>         'PASSWORD': 'decide',

>         'HOST': '127.0.0.1',

>         'PORT': '5432',

>     }

> }

4. Abre el archivo /decide/settings.py y realiza los mismos cambios


## Error al hacer start en una votación
### La página crashea
Comprueba que has creado el auth de la votación correctamente. Si tu entorno es local, comprueba que la url que has asignado es http://localhost:8000 (pon el puerto correspondiente si lo has cambiado)

## Errores en la votación
### Una vez abierta una votación con una pregunta asignada, si hago click en una respuesta, me marca otra casilla
Al registrar una pregunta, los valores de cada respuesta deben ser mayores que cero y diferentes entre sí. Si se le asigna el valor 0 al primer índice de valor, la respuesta registrará otro valor diferente que coincidirá con el índice de otra respuesta. El error en la página que selecciona otra respuesta se da porque Vue confunde el input que estás clickando, y devuelve warnings y errores en la consola del navegador.