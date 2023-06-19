###  **NUEVOS ETIQUETADOS**
> Para mejorar la manera de trabajar en cada millestone y por cada issues. Por lo que se hara de la siguiente manera:
> > Por cada Milestone (Sprint) se asignara las silabas UH seguidas con la numeracion del sprint, en el caso del sprint 0 sera asi **UH00** y por cada issues usaremos el TK001, por lo que quedaria de siguiente manera **_UH00 - TK001_**

###  **ETIQUETAS ANTERIORES**
> En relación al etiquetado anterior se hara una salvedad ya que fueron usados para comitear los requerimientos generados en el proyecto.


### **USO DE GIT**
> Segun la pagina web que hace mencion las maneras de trabajar en git para los branch "DEVELOP, FEATURE Y RELEASE", [Gitflow](https://www.atlassian.com/es/git/tutorials/comparing-workflows/gitflow-workflow), tenemos que tener hacer lo siguiente:

SIN USAR LA INSTALACION DE GITFLOW

1. Crearemos el branch Develop

* git branch Develop
* git push -u origin delevop

2. Crearemos la rama de funcion Feature

* git checkout Develop
* git checkout -b feature-branch

Esto hara que el branch feature utilize a Develop como principal o rama primaria. Por lo que al momento de mergear lo hara a Develop. osea 

* git checkout Develop
* git merge feature_branch

Cuando el branch de Develop este lista se debe mergear a una branch que llamaremos Release por cada vez que se mergee hay que darle una version como por ejemplo:     release 1.0.1

`**Importante** mecionar que al difurcar a rama Release ya no se pueden hacer cambios de script en Develop, solo documentacion correspondiente a la Release.`

Crear ramas Release es otra operación de ramificación sencilla. Al igual que las ramas Feature, las ramas Release se basan en la rama Develop. Se puede crear una nueva rama release utilizando los siguientes métodos.

* git checkout Develop
* git checkout -b Release/1.0.1

En cuanto la Release este lista, se fusionará en las ramas main y Develop, y luego se eliminará la rama release. Es importante volver a fusionarla en la rama develop porque podrían haberse añadido actualizaciones importantes a la rama release, y las funciones nuevas tienen que poder acceder a ellas. Si en tu organización se da mucha importancia a la revisión de código, este sería el lugar ideal para una solicitud de incorporación de cambios.

Para finalizar una rama release, utiliza los siguientes métodos:

* git checkout main
* git merge Release/1.0.1
* git checkout Develop
* git merge release/1.0.1

**En resumen:**

El flujo general de Gitflow es el siguiente:

1. Se crea una rama develop a partir de main.
2. Se crea una rama release a partir de la develop.
3. Se crean ramas feature a partir de la develop.
4. Cuando se termina una rama feature, se fusiona en la rama develop.
5. Cuando la rama release está lista, se fusiona en las ramas develop y main.


## **BACKEND**
Luego de clonar el repositorio será necesario crear un entorno virtual, para eso utilizaremos los comandos de python:

**`Python -m venv ‘mi_entorno’`**

Esto creará el directorio mi_entorno si no existe, y también creará directorios dentro de él que contienen una copia del intérprete de Python y varios archivos de soporte. 

Una vez creado el entorno virtual, podrás activarlo.
En la terminal deben introducir la siguiente línea de comandos:

**`mi_entorno\Script\activate`**
o
**`mi_entorno\Script\activate.bat`**

y para desactivar el entorno virtual solo debes colocar el comando: **deactivate**.

Luego debemos instalar Django si no lo tenemos instalado.

En terminal activaremos el entorno virtual e introduciremos los comandos de instalación de Django

**`mi_entorno\Script\activate`**
y
**`~mi_entorno\pip install django`**

Este comando instalara la ultima versión de Django. Una vez instalado crearemos nuestro proyecto en Django

**`~mi_entorno\$ django-admin startproject mi_proyecto`**

Esto creara un directorio llamado mi_proyecto.

Para correr nuestro proyecto y controlar que todo funcione bien insertaremos el siguiente script:

**`~mi_entorno\$ Python manage.py runserver`**

Esto nos debe mostrar en terminal:

`Realizando comprobaciones del sistema...`

`La verificación del sistema no identificó problemas (0 silenciados).`

`Tiene migraciones sin aplicar; Es posible que su aplicación no funcione correctamente hasta que se apliquen.`

`Ejecute 'python manage.py migrate' para aplicarlos.`

`16 junio 2023 - 15:50:53`

`Django versión 4.2, usando la configuración 'mysite.settings'`

`A partir del servidor de desarrollo en http://127.0.0.1:8000/`

`Salga del servidor con CONTROL-C.`

Ahora el servidor estará corriendo en e puerto http://127.0.0.1:8000/ con su navegador web y vera un mensaje diciendo “¡FELICITACIONES!”. 

O bien sino queremos que corra sobre el puerto 8000 porque ya tenemos otro proyecto corriendo en ese puerto usaremos el siguiente script

**`~mi_entorno\$ Python manage.py runserver 3000`**

Esto correrá el servidor en el puerto http://127.0.0.1:3000/

Ahora bien, crearemos nuestra primera aplicación

**`~mi_entorno\$ Python manage.py startapp miApps`**

Aca vemos como queda el directorio miApps:

`miApps/
    __init__.py
    
    admin.py
    
    apps.py
    
    migrations/
        __init__.py
    
    models.py
    
    tests.py
    
    urls.py
    
    views.py
`
Ahora escribiremos en miApps\views.py lo siguiente:

`	from django.http import HttpResponse

	def index(request):
 
   		return HttpResponse("Hola mundo")
`

En el archivo miApps/Urls.py debemos incluir el siguiente script
	
`	from django.urls import path

	from . import views

	urlpatterns = [
 
  		 path("", views.index, name="index"),
	]
`

Ahora en el directorio raíz de mi_proyecto/Urls.py incluiremos el siguiente script:

`	from django.contrib import admin

	from django.urls import include, path

	urlpatterns = [
 
   		path("miApps/", include("miApps.urls")),
 
   		path("admin/", admin.site.urls),

	]	
`

Y en _mi_proyecto/settings.py_ agregaremos nuestra aplicación en:

`
Installed_apps=[

	‘miApps’

]

`

Esto vinculara a mi_proyecto con miApps.

Ahora comprobaremos que todo este funcionando bien, la manera de hacerlo es corriendo nuestro servidor

**`~mi_entorno\$ Python manage.py runserver`**

Ahora en el navegador donde corre el servidor y suplante el **http://localhost:8000/** por **https://localhost:8000/miApps** y vera un mensaje en pantalla diciendo **_“hola mundo”_**

Muy bien, repasemos lo que hiciemos hasta ahora:

•	Creamos el entorno virtual mi_entorno.
•	Instalamos Djando en el entorno virtual (desde ahora lo llamaremos “env”)
•	Creamos el proyecto  mi_proyecto.
•	Creamos la aplicación miApps y la configuramos para que este vinculada a mi_proyecto y configuramos view.py para que nos muestre un “hola mundo” por pantalla.

Si todo va funcionando como debería ser felicitaciones, vamos al siguiente paso:

**“CREAR UNA BASE DE DATOS”**

Primero paso:
En _setting.py _de _mi_proyecto _en la sección de DATABASES haremos los siguientes cambios

`	
          DATABASES:{

		‘ENGINE’: ‘django.db.backends.mysql’,
		
                ´NAME’: ‘arsalud’,---> nombre de la base de datos a usar
		
                ‘USER’: ‘root’,

		‘PASSWORD’: ‘1234’,

		‘HOST’: ‘localhost’,

		‘PORT’: ‘3306’,

	}

`

Bien, con esto hecho ahora en nuestro MySQL Workbench crearemos una base de datos con un esquema al que lo llamaremos **arsalud**, donde en la configuración colocamos solamente el **password: “1234”** o bien abrimos una nueva terminal primeron instalamos mysqlclient, `**~mi_entorno\$ pip install mysqlclient**`, luego colocamos el siguiente script:

 **`mysql -u root -p`**

nos pedira una contraseña

![](https://user-images.githubusercontent.com/85143329/234152149-9a2936c8-60d0-4cdf-8436-f37915052e4c.png)

una vez que coloquemos la contraseña si todo esta correcto aparecera lo siguiente:

![](https://user-images.githubusercontent.com/85143329/234152449-479781cf-98ca-4f7b-b9ca-abb8be681020.png)

en el bash de myqsl usaremos el siguiente comando para crear la base de datos:

**`create database arsaludfarmacia;`**

**`use arsaludfarmacia;`**

Listo tenemos nuestra base de datos creada y seleccionada podemos volver a la terminal en la que tenemos el entorno virtual de Python y ejecutamos el siguiente comando para hacer las migraciones que crean la estructura de la base de datos

**`python manage.py migrate`**

Terminado este proceso procederemos al tercer paso, crear un super usuario con el comando

**`~mi_entorno\$ python manage.py create superuser`**

Nos devolverá lo siguiente:
`
Username: German -->colocare mi nombre

Email: [germangustavocano@gmail.com](mailto:germangustavocano@gmail.com)

Contraseña: 1234
`

Ahora volvemos a correr nuestro servidor y en la barra de navegación colocaremos _http://localhost:8000/admin _, nos mostrara un formulario de logeo donde colocaremos el nombre y contraseña asignados con anterioridad

![login django](https://www.w3schools.com/django/screenshot_django_admin_login.png)

Ahora ingresara al panel de control de Django donde nos mostrara los grupos y apps que creemos.