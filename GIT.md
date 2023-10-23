# Comandos
* Inicializar un repositorio
**`git init`**

***

* Crear repositorio
**`mkdir nombre_de_la_carpeta`**

***
* Estado del repositorio
**`git status`**

***
* Agregar todos los archivos
**`git .`**

***
* Ver historial de commits (confirmaciones)
**`git log`**

***
* Muestra repositorios remotos vinculados
**`git remote -v`

***
* Muestra lista de ramas locales
**`git branch`**

***
* Muestra los cambios en el directorio y ultimo commit
**`git diff`**
**`git diff archivo.txt`**
**`git diff commit1 commit2`**
***
* Clonar en GitHub
**`git clone URL..`**

***
* Enviar cambios a GitHub
**`git push origin master`**

***
**SUBIR PROYECTO - REPOSITORIO LOCAL**
* Agregar 
**`git add archivo.txt`**

***
* Permite agregar cambios al repositorio
**`git commit -m "nombre_del_commit"`**

***
* Email de GitHub
**`git config --global user.email correo_de_GitHub`**

***
* Usuario de GitHub
**`git config --global user.name user_de_GitHub`**

***

***
**REPOSITORIO REMOTO**
* Indicación para subirlo del R. Local al R. remoto
**`git branch -M main`**

***

* Copiamos el repositorio remoto que nos aparece en GitHub
**`git remote add origin https://github.com/TxbanHub/AR_Suarez.git`**

***
* Hacer efectivo los cambios
**`git push origin main`**