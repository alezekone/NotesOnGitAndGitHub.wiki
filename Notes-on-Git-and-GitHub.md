## Configuración del cliente

git config --global user.name "...mi nombre..."

git config --global user.email "blabla@blabla.com"

Para verificar lo anterior:

git config --global user.name
git config --globar user.email

---------------------------------------------------------

**Trabajo en mi carpeta de proyecto, no en GitHub**

git init

(acá ya podría hacer un config local para este proyecto)

Acá deberíamos crear otra rama (develop) para trabajar en una rama de desarrollo, en vez de hacerlo directamente sobre main (o master), la cual se creó automáticamente.



touch index.html

git add index.html  (o git add .)

git commmit -m "Este es un commit."

---------------------------------------------------------

1) Creo una rama

git branch header-componet

2) Me muevo a la nueva rama para trabajar en ella.

git checkout footer-component

3) Hago mis cambios

....

4) Registro mis cambios en el stage.

git add .

git commit -m "blabla".

5) Ya tengo los cambion en la rama header-componet. Ahora tengo que fusionarla en main/master o development.

5.1) Me paro en la rama de destino.

git checkout main

5.2 ) Hago el merge.

git merge header-component.

6) Una vez que terminamos (hicimos la fusión), eliminamos la rama header-component:

git branch -D header-component

---------------------------------------------------------

**Ahora trabajaré en GitHub**

Desde el sitio de GitHub, creo un nuevo repositorio con el nombre que quiera. Luego, lo vincularemos a nuestro repo local.

1)Le pongo de nombre TP-Funkoshop

Debemos crear el repo __vacío__, por lo cual no crearemos ni un Readme ni un .gitignore (al menos, no desde GitHub).

---------------------------------------------------------

**Volvemos a VS Code**

1) Vinculamos nuestro repo local al remoto en GitHub.
git remote add origin git@github.com:alezekone/TP-Funkoshop.git

2) Verificamos
`git remote -v`

3) Como producto de lo anterior vemos el origin de fetch y de pull (que serán idénticos).

4) Debemos crear una rama main con git branch -M main ???? No estoy seguro.

5) git branch nos muestra en dónde estamos 

6) SUbimos las ramas.

git switch master

git push origin master

git switch develop

git push origin develop

---------------------------------------------------------
## Git Flow Workflow

Es interesante saber como se trabaja con ramas y cuál es la convención para nombrarlas. Para ello, se puede buscar en google "git flow naming".

El mejor recurso para entender esto sería: [este](https://leanpub.com/git-flow/read)



---------------------------------------------------------

## Para crear y movernos a otra rama

Creamos la rama _nombre_de_rama_ y nos ubicamos en ella para trabajar:
git checkout -b nombre_de_rama

Una alternativa a lo anterior, pero en dos pasos, sería:  
git branch nombre_de_rama      // Con esto creo la rama nueva.  
git checkout nombre_de_rama    // Con esto me muevo a la nueva rama.  

Y qué diferencia hay con "git switch" ???  

Con "git checkout SHA"  (Con SHA quiero decir el SHA de un punto en el historial del git) cambiamos a un punto cualquiera en el historial (commit) de git, es decir, que nos solo nos permite movernos a otra rama, sino a cualquier commit !!!  

El siguiente [artículo de FreeCodeCamp](https://www.freecodecamp.org/espanol/news/git-switch-branch-como-cambiar-la-rama-en-git/), especialmente a partir del título "¿Qué es un estado HEAD separada?".  

Muy intersante es también la [documentación oficial](https://git-scm.com/docs/git-switch), en donde se lee: "Switch to a specified branch. The working tree and the index are updated to match the branch. All new commits will be added to the tip of this branch."  

-----------------------------------------------------

## Convenciones para nombrar ramas

Para conocer las convenciones, googlear "git flow naming".
Un link super interesante sería [este](https://leanpub.com/git-flow/read), que muestra un gráfico muy, pero muy bueno.
La siguiente es una imagen tomada de este último link, pero hay mucho más allí, todo muy bien ilustrado.

![Gráfico de git workflow](https://leanpub.com/site_images/git-flow/git-flow-nvie.png)

Las convenciones serán del tipo:
bugfix/rama_blabla   --> para arreglar un bug en la rama developer.
hotfix/rama_blabla   --> para arreglar un bug en la rama master (o main).
feature/rama_blabla   --> para agregar una nueva funcionalidad.
test/rama_blabla   --> para los tests (auun no me queda del todo claro).

Podemos ver lo anterior en el [minuto 50 del video de la mission 4](https://youtu.be/U0HfMPfS5cI?t=2982) del TP.

De la rama master (o main) dice que es una rama protegida. De la rama develop, dice que es una rama semi-protegida.

-----------------------------------------------------

## Prueba 2023.11.23 - Cambios en estructura de directorios mediante movimiento
Es interesante leer [este](https://docs.github.com/es/repositories/working-with-files/managing-files/moving-a-file-to-a-new-location) link y también [este](https://docs.github.com/es/repositories/working-with-files/managing-files/renaming-a-file) de la documentación oficial de GitHub. Utilizaré **"git mv"**.  

La idea de esta prueba es la siguiente:  
1.- El usuario 1 crear una estructura de directorio con archivos así:  
~~~
      index.html  
      css/estilos.txt (sí, sí, ".txt", no importa, es una prueba)  
      js/indexjs.txt  
      pages/pagina1.txt  
      pages/pagina2.txt  
      pages/pagina3.txt  
      readme.md  
~~~
2.- El usuario 2 clona este repo. Ahora ambos usuarios tienen el mismo contenido.  
3.- El usuario 1 modifica -en su working directory- el contenido del archivo pages/pagina1.txt. NO hace push.  
4.- El usuario 2 crea -en su working directory- la carpeta "public_html" y, luego, -_utilizando **"git mv"**_- mueve los directorios "pages", "js" y "css" a la carpeta recién creada. NO hace push. Entonces hacemos:  
~~~
      git mv pages public_html/pages  
      git mv css public_html/css  
      git mv js public_html/js  
~~~
5.- Ahora, el usuario 1 cambia el contenido del archivo pages/pagina1.txt y pages/pagina3.txt. Luego, hace un commit y un push.  
6.- Ahora, el usuario 2, que había movido carpetas a public_html, quiere hacer un push con esos cambios al repo. Antes de ello, tendrá que hacer un pull.(y antes de eso, todavía debe hacer un commit con aquellos movimientos y un cambio en el index.html del raíz). Veamos:  

6.1 git add .    ---> Ok  
6.2 git commit   ---> Ok  
6.3 git pull     ---> CONFLICT  
~~~  
CONFLICT (modify/delete): pages/pagina1.txt deleted in HEAD and modified in 2fd74b920506e0c1a6ceab19b39e98bdd93d5125.
Version 2fd74b920506e0c1a6ceab19b39e98bdd93d5125 of pages/pagina1.txt left in tree.
CONFLICT (modify/delete): pages/pagina3.txt deleted in HEAD and modified in 2fd74b920506e0c1a6ceab19b39e98bdd93d5125.
Version 2fd74b920506e0c1a6ceab19b39e98bdd93d5125 of pages/pagina3.txt left in tree.
Automatic merge failed; fix conflicts and then commit the result.
~~~  
6.4 git push ---> Bueno, todavía no es posible hacer el push, porque ni siquiera me deja hacer el pull, según vemos en el mensaje anterior !!! Es significativo mencionar que tras hacer el pull frustrado, ahora tengo -en el raíz del working directory- pages/pagina1.txt y pages/pagina3.txt, esto agregado a lo que tenía al momento de iniciar el intento de pull (es decir, los que están en la carpeta public_html). Además, en el archivo .git/MERGE_MSG se lee lo siguiente:

~~~ 
Merge branch 'main' of https://github.com/alezekone/NotesOnGitAndGitHub
  
\# Conflicts:  
\#      pages/pagina1.txt  
\#      pages/pagina3.txt  
~~~ 

Bueno, solucioné el conflicto de un modo que no me convence, pero bueh. Hice lo siguiente:  
git add pages/pagina1.txt  
git add pages/pagina3.txt  

Luego de lo anterior, quedaron los archivos que el usuario 1 modificó en pages/pagina1.txt y pages/pagina3.txt.  
Y luego:  
git commit -m "Se solucionó el conflicto sumando ambos archivos".  

Pienso que la solución podría haber sido que el usuario 1 creara también una carpeta public_html e hiciera un git mv de los archivos en cuestión hacia ella. Luego, seguramente habría también conflictos, pero se solucionan editando el archivo que queda y resolviendo el conflicto en ese lugar. Veré y anotaré solo las conclusiones.  

# Merge & Ramas Locales y Remotas

## Merge en repo local, sin y con Conflicto

[Merge en repo local, sin y con Conflicto](https://www.youtube.com/watch?app=desktop&v=tFr0Vg1q9Eg). Clarito y muy completo.

## Trabajando con Ramas Locales y Remotas

[Ejemplo en YouTube.](https://www.youtube.com/watch?v=0ErDzT_1yNo) Sin dudas habrá mejores, pero al menos este funciona.

[Otro ejemplo en YouTube](https://www.youtube.com/watch?v=eGEDlVclqcA) Este ejempo nos permite crear una rama en GitHub, y luego con GitBash usando fetch y checkout, traerla a nuestro repo local para trabajar sobre ella.

[Otro de YouTube](https://www.youtube.com/watch?v=_1IgkSx4pjQ) En este ejemplo, vemos cómo eliminar ramas en los repos local y remoto de forma totalmente independiente, actuando en ambos casos con GitHub exclusivamente.








