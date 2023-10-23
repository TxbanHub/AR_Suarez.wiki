# Comandos
* Inicializar un repositorio
**`git init`**

***

* Crear repositorio
**`mkdir nombre_de_la_carpeta`**

***

* Muestra que archivos no han sido registrados
**`git status`**

***

* Muestra los archivos modificados
**`git status -s`**

***

* Agregar archivo
**`git add archivo.txt`**

***

* Agregar todos los archivos
**`git .`**

***

* Permite guardar los cambios (instantánea)
**`git commit -m "Descripción"`**

***

* Ver historial de cambios
**`git log`**  |
**`git --all`**  |
**`git --all --oneline`**  |
**`git --all --graph`**  |
**`git --all nombre_commit_o_rama`**

***

* Muestra los cambios en el directorio y ultimo commit
**`git diff`**  |
**`git diff archivo.txt`**  |
**`git diff commit1 commit2`**

***

* Permite Viajar al commit en específico f52f3da eliminando los cambios o restaurar los archivos
**`git reset --hard "f52f3da"`**

***

* Viajar a un commit especifico
**`git reset --hard "f52f3da"`**

***

* Eliminar cambios pero manteniendo los cambios en el repositorio
**`git reset --soft HEAD-(NUM de commits a eliminar)`**

***

* Crear un archivo
**`touch nombre_del_archivo`**

***

* Editar un archivo
**`nano nombre_del_archivo`**

***

* Eliminar un archivo
**`git rm nombre_del_archivo`**

***

* Clonar en GitHub
**`git clone URL..`**

***

* Muestra repositorios remotos vinculados al R. Local
**`git remote -v`**

***

* Muestra lista de ramas locales
**`git branch`**

***

* Crear nueva rama
**`git branch nombre_de_la_rama`**

***

* Cambiar de rama
**`git checkout nombre_de_la_rama`**

***

* Enviar cambios a la rama (main o master)
**`git push origin master/main`**

***

* Eliminar rama
**`git branch -d nombre_de_la_rama`** (con cambios fusionados)      |
**`git branch -D nombre_de_la_rama`** (con o sin cambios fusionados)

***

* Permite actualizar y enviar los archivos del R. Local al R. Remoto
**`git push`**

***

* Permite actualizar y enviar los archivos del R. Remoto al R. Local
**`git pull`**

***

* Actualiza y envia los cambios automáticamente del Remoto->Local o Local->Remoto
**`git fetch`**

***

* Actualizar rama
**`git pull origin nombre_de_la_rama`**

***

* Fusionar rama
**`git merge nombre_de_la_rama`**

***

* Eliminar rama del repositorio remoto
**`git push origin --delete nombre_de_la_rama`**