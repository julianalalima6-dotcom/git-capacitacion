###### ¿Qué significan esos signos?

###### \- -: contenido anterior que fue eliminado o reemplazado.

###### \- +: contenido nuevo que agregaste.



|git --versión||
|-|-|
|**set home=%userprofile%**|cambia HOME a tu carpeta y quita el "Permission denied"|
|**echo %home%**|muestra dónde estaba guardando Git (salió Z:\\, ahí estaba el problema|
|**echo %userprofile%:**|muestra tu carpeta de usuario (C:\\Users\\Juliana.LaLima).|
|**git config --global user.name "Juliana La Lima"**|guarda el nombre|
|**git config --global user.email "julianalalima6@gmail.com"**|guarda el usuario|
|**git config --global--list**|confirma el nombre y el usuario quedo bien|



para crear el repositorio

|**cd /d C:\\Users\\Juliana.LaLima**|para crear un repo es necesario ubicarse en esta carpeta y /d hace que el cd cambie de disco|
|-|-|
|**mkdir git-capacitacion**|crea una carpeta|
|**cd git-capacitacion**|entra a la carpeta|
|**git init**|inicializa la carpeta normal en un repositorio|
|**git status**|nos dice como esta el repositorio|
|**git commit -m "comentario"**|sube el commit y agrega un comentario e identifica que hizo esa version|
|**Notepad readme.md**|abre un bloc de nota para crear o editar readme.md|
|**type readme.md**|muestra lo que contiene el notepad|
|**git log --oneline**|Muestra el historial de commits de manera resumida.|
|**echo # controlstock > readme.md**|permite sobrescribir desde cmd a Notepad|
|**echo # Proyecto personal para practicar Git. >> readme.md**|agrega sobre el note pad|
|**git log**|Muestra el historial de commits con mas detalles que --oneline|
|**git log --oneline**|Muestra el historial de commits|



Git add



|**git add ControStock.html**|Agrega únicamente los cambios de index.html al área de preparación.|
|-|-|
|**git add.**|Agrega todos los cambios|



&#x20;**Historial y diferencias: git log, git show, git diff**

|**git log**|Muestra el historial de commit que se han hecho del mas reciente al mas antiguo|
|-|-|
|**git diff**|Este comando compara los archivos modificados con la última versión guardada en Git.|
|**git add ControlStock.html**|Este comando prepara específicamente los cambios del archivo ControlStock.html.|
|**git diff --staged**|Este comando muestra las modificaciones que ya están preparadas para guardarse en un commit.|
|**git commit -m "style: actualizar encabezado"**|Agreagu un comentario|



###### **Ramas -Nivel intermedio**



|**git branch**|Este comando muestra las ramas que existen en tu proyecto.|
|-|-|
|**git switch -c feature/styles**|1. Crea una rama nueva llamada feature/estilos.<br />2. Te cambia automáticamente a esa rama.|

###### 

###### **7. Integrar ramas: git merge**



|**git switch main**|Cambiar a la rama main |
|-|-|
|**git merge feature/estilos**|Git integra en la rama donde estás actualmente (main) los cambios que guardaste en feature/estilos.|
|**git switch -c feature/agregar tareas**|crea nueva rama y te cambia a ella |



|**git remote add origin <URL> (sin las etiquetas)<br />**|Este comando conecta tu repositorio local con el repositorio que creaste en GitHub.|
|-|-|
|**git remote -v**|Te muestra los repositorios remotos que tienes configurados.|
|**git push -u origin main**|Este comando subió tu rama main desde tu computadora hasta GitHub.|
|**git clone URL git-copia**|Este comando descargó una copia del repositorio de GitHub en tu computadora.|
|**cd git-copia**|entra a la carpeta de la copia |



###### **Comandos nuevos** 



|**git remote add origin <URL> (sin las etiquetas)<br />**|Este comando conecta tu repositorio local con el repositorio que creaste en GitHub.|
|-|-|
|**git remote -v**|Te muestra los repositorios remotos que tienes configurados.|
|**git push -u origin main**|Este comando subió tu rama main desde tu computadora hasta GitHub.|
|**git clone URL git-copia**|Este comando descargó una copia del repositorio de GitHub en tu computadora.|
|**cd git-copia**|entra a la carpeta de la copia|



























