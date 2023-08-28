**Notes on Git and GitHub**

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










