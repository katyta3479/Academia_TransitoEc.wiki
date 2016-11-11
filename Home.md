#Ejemplo de Aplicación en Django

##La siguiente aplicación es un ejemplo como se debe realizar una aplicación en Django

Primero se instalan algunas librerías que nos servirán para utilizar django y python:

***
```
sudo apt-get update 
sudo apt-get install python-dev
sudo apt-get install python-setuptools
```
***

También se instalan librerías para trabajar con entornos, es decir se puede trabajar con diferentes versiones de django.
***
```
sudo easy_install pip
sudo pip install vitualenv
```
***

Procedemos a crear un entorno,primero creamos un directorio  instalando una versión específicamente

***
```
virtualenv /home/katyta/misentornos/entorno1
pip install django==1.8
```
***

## Ojo: Dentro de un entorno no se utiliza sudo, sino pip.

Para activar el entorno utilizamos:

***
```source /home/katyta/misentornos/academia/bin/activate```
***

para activar el entorno utilizamos:

***
```source /home/katyta/misentornos/academia/bin/deactivate```
***

También para que se comunique python con django instalamos 

***
```pip install psycopg2```
***

Es recomendable agregar un directorio para guardar nuestras aplicaciones de django, con el siguiente comando se crea un proyecto de django:

***
```django-admin startproject transito_ec```
***

Notablemente ya podremos observar que se creó una nueva carpeta dentro del directorio que alojaremos nuestras app django

luego creamos la app de django:

***
```python manage.py startapp autos```
***

De nuevo se creará dentro de la carpeta transito_ec, una carpeta de nuestra aplicación llamada autos

![autos](https://github.com/katyta3479/Academia_TransitoEc/blob/master/autos.png?raw=true)

Ahí encontraremos un archivo con el nombre settings.py, donde tenemos que que poner el nombre de nuestra bd, usuario, etc.

![setting.py](https://github.com/katyta3479/Academia_TransitoEc/blob/90fad63944836770cdb5d26e03445768a01720fb/Captura%20de%20pantalla%20de%202016-11-10%2016:40:44.png?raw=true)

En el mismo archivo tenemos que agregar en la linea de INSTALLED_APPS nuestra aplicación para que pueda ejecutar

![app](https://github.com/katyta3479/Academia_TransitoEc/blob/90fad63944836770cdb5d26e03445768a01720fb/Captura%20de%20pantalla%20de%202016-11-10%2016:40:57.png?raw=true)

En el archivo admin.py tambien se agregan las entidades de mi modelo

![entidades](https://github.com/katyta3479/Academia_TransitoEc/blob/90fad63944836770cdb5d26e03445768a01720fb/Captura%20de%20pantalla%20de%202016-11-10%2016:53:58.png?raw=true)

Ahora volviendo al terminal entramos a la carpeta de Mis Djangos y abrimos la carpeta que está el proyecto transito_ec y ponemos el siguiente comando que sirve 

***
```python manage.py inspectdb > models.py```
***

Se creará un nuevo models.py y eso lo reemplazamos con el mismo archivo de la carpeta donde esa la app autos


![models](https://github.com/katyta3479/Academia_TransitoEc/blob/master/models.png?raw=true)
Se utiliza los siguientes comandos para migrar las entidades y relaciones de nuestro modelo

***
```
python manage.py migrate
python manage.py migrate
```
***

Se procede a crear un usuario para poder ingresar a la app con el siguiente comando:

***
```python manage.py createsuperuser```
***

finalmente iniciamos la app

***
```python manage.py runserver```
**

Se muestra en el navegador lo siguiente

![Admin](https://github.com/katyta3479/Academia_TransitoEc/blob/master/admin.png?raw=true)

![vehiculo](https://github.com/katyta3479/Academia_TransitoEc/blob/master/vehiculo.png?raw=true)