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


### **BACKEND**
> Luego de clonar el repositorio será necesario crear un entorno virtual, para eso utilizaremos los comandos de python:

**`Python -m venv ‘mi_entorno’`**

> Esto creará el directorio mi_entorno si no existe, y también creará directorios dentro de él que contienen una copia del intérprete de Python y varios archivos de soporte. 

> Una vez creado el entorno virtual, podrás activarlo.
En la terminal deben introducir la siguiente línea de comandos:

`**mi_entorno\Script\activate**
o
**mi_entorno\Script\activate.bat**`

> y para desactivar el entorno virtual solo debes colocar el comando: **deactivate**.

> Luego debemos instalar Django si no lo tenemos instalado.

> En terminal activaremos el entorno virtual e introduciremos los comandos de instalación de Django

**`mi_entorno\Script\activate`**
**`~mi_entorno\pip install django`**

Este comando instalara la ultima versión de Django. Una vez instalado crearemos nuestro proyecto en Django
~mi_entorno\$ django-admin startproject mi_proyecto

Esto creara un directorio llamado mi_proyecto.
Para correr nuestro proyecto y controlar que todo funcione bien insertaremos el siguiente script
~mi_entorno\$ Python manage.py runserver


Esto nos debe mostrar en terminal:
