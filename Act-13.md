Digrama con las clases explicacion
![](https://www.pinterest.ca/pin/862580134865608051)

Guías:
Configuración 

1.	Inicializar el repositorio donde esta el código fuente del proyecto
2.	Se cambiaran los directorios a /path/to/Project
3.	Se creara un archivo con  echo “nombre del archivo” >>CommitTest.txt
4.	Se agresa el commitTest al entorno  con git add CommitTest.txt
5.	Se agrega un mensaje con la descripción del trabajo con. git commit -m “descripción”
6.	Para finalizar y añadir todos los archivos se ejecuta  git add –all

Para configurar el repositorio se agrega un URL del repositorio 

1.	git remote add <remote_name> <remote_repo_url>
2.	git push -u <remote_name> <local_branch_name>
esta ultima mandara la rama al repositorio local, despues se procedera a configurar la informacion.
3.	git config –global user.name <name>
4.	git config –local user.email <email>
5.	git config –global –edit

Ejecución 

Para poder ejecutar el programa desde el código fuente   el repositorio debe estar en esta ruta /etc/apt/sources.list
Se abre la terminal para poder ejecutarlo 

Apt-get build-dep nombre_del_programa 
Apt-get -b source nombre_del_programa 
Dpkg -I nombre_del_programa 
