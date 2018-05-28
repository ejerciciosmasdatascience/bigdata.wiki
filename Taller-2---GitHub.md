# TALLER GIT HUB

## 1.1	Iniciar GIT
Git permite que grupos de personas trabajen en los mismos documentos (a menudo código) al mismo tiempo, y sin dañar su trabajo. Es un sistema de control de versiones distribuidas.
Definan un directorio en el cual quieran trabajar, por ejemplo " git ". Para inicializar un repositorio de Git aquí, escriba el siguiente comando:
### git init
### git config --global user.name "su nombre"
### git config --global user.email "sumail@asociadoagithub.com"
### git config --global core.autocrlf true
### git config --list

## 1.2	Comprobación del estado
¡Buen trabajo! Como Git nos acaba de decir, nuestro directorio " git " ahora tiene un repositorio vacío en /.git/. El repositorio es un directorio oculto donde opera Git.
A continuación, escriba el comando git status para ver cuál es el estado actual de nuestro proyecto:
### git status

## 1.3	Agregar y comprometer
Creé un archivo llamado prueba.txt o el que desee en el repositorio de " git " .
Ejecute nuevamente el comando git status para ver cómo ha cambiado el estado del repositorio:
### git status

## 1.4	Agregar cambios
Bueno, parece que nuestro repositorio Git está funcionando correctamente. ¿Nota cómo Git dice que prueba.txt está "sin seguimiento"? Eso significa que Git ve que prueba.txt es un archivo nuevo.
Para decirle a Git que comience a rastrear los cambios realizados en prueba.txt, primero debemos agregarlo al área de trabajo usando git add.
### git add prueba.txt

## 1.5	Comprobar de cambios
¡Buen trabajo! Git ahora está rastreando nuestro archivo prueba.txt. Vamos a ejecutar el estado de git nuevamente para ver dónde nos encontramos:
### git status

## 1.6	Ejecutar cambios
¿Te das cuenta de cómo Git dice que los cambios deben ser enviados “commit”? Los archivos enumerados aquí están en el Área de trabajo y aún no están en nuestro repositorio. Podríamos agregar o eliminar archivos de trabajo antes de almacenarlos en el repositorio.
Para almacenar nuestros cambios por etapas, ejecutamos el comando de confirmación con un mensaje que describe lo que hemos cambiado. Hagámoslo ahora escribiendo:
### git commit -m "agregue un archivo para probar como se ve esto"

1.7 ## Agregar todos los cambios
Tambien se puede usar comodines si desea agregar muchos archivos del mismo tipo. Para ello en la carpeta central de git, agreguen varios archivos, por ejemplo con terminación.txt.
Ahora a agregarlos, cuidado con los apostrofes, sin ellos esto no funciona. 
### git  add  *.txt

## 1.8	Enviar todos los cambios 
De acuerdo, has agregado todos los archivos de texto al área de preparación. No dude en ejecutar el estado de git para ver lo que está por cometer. Si se ve bien, ve y corre:
### git commit -m "Agregue todos mis archivos aqui"
## 1.9	Historia
Así que hicimos algunos commits. Ahora vamos a examinarlos para ver en qué hemos cambiado.
Afortunadamente para nosotros, hay un registro de git. Piense en el registro de Git como un diario que recuerda todos los cambios que hemos cometido hasta ahora, en el orden en que los ejecutamos. Intente ejecutarlo ahora: 
### git log

## 1.10	Repositorios Remotos
Ahora con el repositorio que se creo cuando generaron su cuenta utilicémoslo o este de ejemplo https://github.com/ejerciciosmasdatascience/githubtaller.git. Para enviar nuestro repositorio local al servidor de GitHub, necesitaremos agregar un repositorio remoto.
Este comando toma un nombre remoto y una URL de repositorio, que en su caso es https://github.com/ejerciciosmasdatascience/githubtaller.git .
Adelante, ejecute git remote add con las siguientes opciones:
### git remote add origin enlace_repositorio

## 1.11	Enviando los datos (push) de forma remota
El comando push le dice a Git dónde poner nuestros commits cuando estemos listos, y ahora estamos listos. Así que enviemos nuestros cambios locales a nuestro repositorio de origen (en GitHub).
El nombre de nuestro control remoto es origen y el nombre del repositorio local predeterminado es maestro. El -u le dice a Git que recuerde los parámetros, de modo que la próxima vez simplemente podemos ejecutar git push y Git sabrá qué hacer.  
### git push -u origin master
## 1.12	Tirando de forma remota
Supongamos que ha pasado un tiempo. Hemos invitado a otras personas a nuestro proyecto de GitHub que han retirado sus cambios, hecho sus propios commits y pushs.
Podemos verificar los cambios en nuestro repositorio GitHub y desplegar cualquier cambio nuevo ejecutando:
### git pull origin master

## 1.13	Diferencias
Sirve para verificar cambios que han sucedido en los archivo por ejemplo si modificamos alguno de nuestros archivos y le haces commit. Se puede verificar que fue lo que cambio con git diff.
En este caso, queremos la diferencia de nuestra confirmación más reciente, a la que podemos hacer referencia utilizando el puntero HEAD.
### git diff HEAD
 
## 1.14	Diferencias por etapas
Otro gran uso de diff es observar los cambios dentro de los archivos que ya han sido organizados. Recuerde, los archivos de trabajo son archivos que le hemos dicho a git que están listos para ser ejecutados con commit.
Usemos carpeta add para la etapa carpeta / prueba_2.txt, que acabo de agregar a la familia para usted.
### git add carpeta/prueba_2.txt
 
## 1.15	Diferencias por etapas 
Bien, ahora adelante y ejecute git diff con la opción --staged para ver los cambios que se acaban de realizar. Debería ver que se creó octodog.txt.
### git diff --staged
El uso de 'git diff' le brinda una buena visión general de los cambios que ha realizado y le permite agregar archivos o directorios de uno en uno y enviarlos por separado.

## 1.16	Restableciendo el escenario
Entonces, ahora que prueba_2 es parte de la carpeta. Se va a eliminar prueba_2.txt.
Puede eliminar archivos usando el comando git reset. Continúa y elimina git / prueba_2.txt.
### git reset  carpeta/prueba_2.txt

## 1.17	Deshacer
El reinicio de git hizo un excelente trabajo al desglosar prueba_2.txt, pero notará que todavía está allí. Él ya no está más. Sería genial si pudiéramos volver a cómo estaban las cosas antes.
Los archivos se pueden volver a cambiar a cómo estaban en la última confirmación mediante el comando: git checkout - <target>. Continúa y deshazte de todos los cambios desde el último commit para prueba.txt 
### git checkout -- prueba.txt
 
## 1.18	Ramificación 
Cuando los desarrolladores están trabajando en una característica o error, a menudo crean una copia  de su código para poder hacer commits por separado. Luego, cuando terminen, pueden fusionar estas copias  nuevamente en  una versión maestra principal.
Queremos eliminar todos estos, así que vamos a crear una versión llamada clean_up, donde haremos todo el trabajo
### git branch clean_up
## 1.19	Cambiar de versiones / ramas
Ahora, si escribe git branch, verá dos ramas locales: una rama principal llamada master y su nueva rama llamada clean_up.
Puedes cambiar de ramas usando el comando git checkout <branch>. Pruébelo ahora para cambiar a la rama clean_up:
### git checkout clean_up
## 1.20	Eliminar archivos 
Ahora que se esta en la versión de trabajo en común, se pueden eliminar todas las ramas utilizando el comando git rm, que no solo eliminará los archivos reales del disco, sino que también eliminará los archivos para nosotros.
Vas a querer usar un comodín de nuevo para obtener todas las versiones en un barrido 
### git rm *.txt
¿qué sucede si desea eliminar una carpeta completa? Puede usar la opción recursiva en git rm: git rm -r folder 
Esto removerá recursivamente todas las carpetas y archivos del directorio dado.
## 1.21	Cambios de rama comprometidos
Ahora que se eliminaron todos los archivos , se necesita confirmar estos cambios .
### git commit -m "Eliminar todos los archivos"
 
## 1.22	Cambiar de nuevo a maestro
Ahora se sincroniza los cambios con el repositorio maestro
### git checkout master
## 1.23	Realizar una sincronización con repositorios
Ya estamos en la rama principal, así que solo necesitamos decirle a Git que sincronice la rama clean_up en ella:
### git merge clean_up
Conflictos en el Merge : Conflictos de combinación pueden ocurrir cuando los cambios se realizan en un archivo al mismo tiempo. Mucha gente se asusta cuando ocurre un conflicto, no son tan aterradores, solo necesitas decidir qué código guardar.
 
## 1.24	Manteniendo las cosas limpias
Ya que el repositorio esta actualizado , ya no es necesario tener la rama de clean_up. Se puede usar git branch -d <branch name> para eliminar una rama. Continúa y elimina la rama clean_up 
### git branch -d clean_up
## 1.25	Nuestro Push Final
Se ha llegado al final de este taller . a utilizarlo mucho más!
### git push
 

