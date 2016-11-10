#Ejemplo de Aplicación en Django

##La siguiente aplicación es un ejemplo como se debe realizar una aplicación en Django

Para que haya mejor funcionamiento es mejor trabajar en linux.

primero se instalan algunas librerias que nos serviran para utlizar django y python:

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

procedemos a crear un entorno,primero creamos un directorio  instalando una versión específicamente

***
```
virtualen /home/katyta/entornos/academia
pip install django==1.8
```
***

##Ojo: dentro de un entorno no se utiliza sudo, sino pip

para activar el entorno utilizamos:

***
```source /home/katyta/misentornos/academia/bin/activate```
***

para activar el entorno utilizamos:

***
```source /home/katyta/misentornos/academia/bin/deactivate```
***

tambien para que se comunique python con django instalamos 

***
```pip install psycopg2```
***


es recomendable agregar un directorio para guardar nuestras aplicaciones de django, con el siguiente comando se crea un proyecto de django:

***
```django-admin startproject academia31-ejemplo```
***

Notablemente ya podremos observar que se creó una nueva carpeta dentro del directorio que alojaremos nuestras app django

luego creamos la app de django:

***
```python manage.py startapp personal```
***







