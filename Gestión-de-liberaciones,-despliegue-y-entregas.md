
En este apartado de la wiki se tratarán los procesos, técnicas y herramientas para la gestión de las liberaciones, despliegue y entregas del proyecto.

Los cambios del grupo individual Penyagolosa 3 se producen en ramas creadas a partir de develop para cada funcionalidad. Una vez completada y probada la funcionalidad de la rama, se propone el merge con la rama develop. Probado el funcionamiento común en develop, se propone el cambio a master.

Desde master, se solicita un pull request a la rama develop del repositorio común, donde se probarán los cambios con los demás grupos. Una vez confirmado el funcionamiento de la aplicación, se realiza merge de los cambios a la rama master. Desde master se moverán los cambios a deploy, que será la que tenga las funciones de integración continua o deploy manual con la aplicación en producción en Heroku.

# Despliegue en Heroku

Para el despliegue en Heroku se siguen los siguientes pasos:

## Cambios y configuraciones

* Actualización del requirements.txt con las librerías para importación de settings en Heroku y servidor web en UNIX. Se añaden las dos últimas librerías y se hace downgrade a psycopg2-binary de 2.8.4 > 2.7.4.
~~~
Django==2.0
pycryptodome==3.6.6
djangorestframework==3.7.7
django-cors-headers==2.1.0
requests==2.18.4
django-filter==1.1.0
psycopg2-binary==2.7.4
django-rest-swagger==2.2.0
coverage==4.5.2
django-nose==1.4.6
jsonnet==0.12.1
django-heroku
gunicorn
~~~
* Añadimos un nuevo archivo **runtime.txt** al directorio raiz del proyecto para desplegar con python3.7.2 en Heroku:
~~~
python-3.7.12
~~~
* En decide/local_settings.py cambiamos las urls del despliegue local al dominio de la aplicación en Heroku:
~~~
BASEURL = 'https://decide-penyagolosa.herokuapp.com'

APIS = {

'authentication': BASEURL,

'base': BASEURL,

'booth': BASEURL,

'census': BASEURL,

'mixnet': BASEURL,

'postproc': BASEURL,

'store': BASEURL,

'visualizer': BASEURL,

'voting': BASEURL,

}
~~~
* En decide/decide/settings.py cambiamos *ALLOWED_HOSTS* y a;adimos APIS:
~~~
ALLOWED_HOSTS = ['*']
~~~

~~~
BASEURL = 'https://decide-penyagolosa.herokuapp.com'

APIS = {

'authentication': BASEURL,

'base': BASEURL,

'booth': BASEURL,

'census': BASEURL,

'mixnet': BASEURL,

'postproc': BASEURL,

'store': BASEURL,

'visualizer': BASEURL,

'voting': BASEURL,

}
~~~
* Cambiamos la configuración de la base de datos por la que nos da heroku. 
* Añadimos al final la librería de heroku para que pueda leer las configuraciones:
~~~
import django_heroku

django_heroku.settings(locals())
~~~

* Finalmente, creamos un nuevo el archivo Procfile al directorio raíz del proyecto con las siguientes líneas para se ejecuten en el SSH del dyno. Esto permitirá realizar la migración de la base de datos y abrir un servidor web con nuestra aplicación. 
~~~
% prepara el repositorio para su despliegue. 
release: sh -c 'cd decide && python manage.py migrate'
% especifica el comando para lanzar Decide
web: sh -c 'cd decide && gunicorn decide.wsgi --log-file -'
~~~

## Despliegue
Para el despliegue subiremos los cambios a la rama master o main del proyecto. Para esto se crea un remote al proyecto con el nombre de nuestra aplicación de Heroku:
~~~
heroku git:remote -a "app name"
~~~

Y comenzamos el deploy realizando push a la rama remota de Heroku desde main:
~~~
git push heroku master
~~~


# Despliegue en Docker
## Cambios y configuraciones
 - Cambio en el docker-compose.yml
~~~
services:
  db:
    restart: always
    container_name: decide_db
    image: postgres:10.15-alpine
    volumes:
      - db:/var/lib/postgresql/data
    networks:
      - decide
    environment:
      - POSTGRES_PASSWORD=postgres
~~~
 - Agregamos cambio al docker-setting.py
~~~
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'postgres',
        'USER': 'postgres',
        'PASSWORD':'postgres',
        'HOST': 'db',
        'PORT': 5432,
    }
}

BASEURL = 'http://10.5.0.1:8000'

APIS = {
    'authentication': 'http://10.5.0.1:8000',
    'base': 'http://10.5.0.1:8000',
    'booth': 'http://10.5.0.1:8000',
    'census': 'http://10.5.0.1:8000',
    'mixnet': 'http://10.5.0.1:8000',
    'postproc': 'http://10.5.0.1:8000',
    'store': 'http://10.5.0.1:8000',
    'visualizer': 'http://10.5.0.1:8000',
    'voting': 'http://10.5.0.1:8000',
}
~~~
Y por último la actualización del Dockerfile
~~~

RUN git clone https://github.com/Decide-part-Penyagolosa/Decide.git .
RUN pip install -r requirementsDocker.txt
~~~

## Despliegue
Una vez realizada las configuraciones oportunas, los últimos pasos a realizar serían:
~~~
heroku create decide
git push heroku master
~~~

