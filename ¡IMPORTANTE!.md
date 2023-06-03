###  **NUEVOS ETIQUETADOS**
> Para mejorar la manera de trabajar en cada millestone y por cada issues. Por lo que se hara de la siguiente manera:
> > Por cada Milestone (Sprint) se asignara las silabas UH seguidas con la numeracion del sprint, en el caso del sprint 0 sera asi **UH00** y por cada issues usaremos el TK001, por lo que quedaria de siguiente manera **_UH00 - TK001_**

###  **ETIQUETAS ANTERIORES**
> En relación al etiquetado anterior se hara una salvedad ya que fueron usados para comitear los requerimientos generados en el proyecto.


### **USO DE GIT**
> Segun la pagina web que hace mencion las maneras de trabajar en git para los branch "DEVELOP, FEATURE Y RELEASE", [Gitflow](https://www.atlassian.com/es/git/tutorials/comparing-workflows/gitflow-workflow), tenemos que tener hacer lo siguiente:

SIN USAR LA INSTALACION DE GITFLOW

1. Crearemos el branch Develop
> > git branch Develop
> > git push -u origin delevop
2. Crearemos la rama de funcion Feature
> > git checkout Develop
> > git checkout -b feature-branch

Esto hara que el branch feature utilize a Develop como principal o rama primaria. Por lo que al momento de mergear lo hara a Develop. osea 

> > git checkout Develop
> > git merge feature_branch

