# **Introducción**
Django es un framework de desarrollo web del lado del servidor extremadamente popular y con todas las funciones, escrito en Python. El módulo que muestra es la razon de que Django es uno de los frameworks de servidores web más populares, cómo configurar un entorno de desarrollo, y cómo iniciarse en el uso para crear sus propias aplicaciones Web.
Al igual que Django , Angular tambien es un framework de JavaScript de código abierto, mantenido por Google, que se utiliza para crear y mantener aplicaciones web de una sola página. Su objetivo es aumentar las aplicaciones basadas en navegador con capacidad de Modelo Vista Controlador (MVC), en un esfuerzo para hacer que el desarrollo y las pruebas sean más fáciles.

La biblioteca lee el HTML que contiene atributos de las etiquetas personalizadas adicionales, entonces obedece a las directivas de los atributos personalizados, y une las piezas de entrada o salida de la página a un modelo representado por las variables estándar de JavaScript. Los valores de las variables de JavaScript se pueden configurar manualmente, o recuperados de los recursos JSON estáticos o dinámicos.

En esta ocasión se ha considerado la oportunidad de combinar ambos frameworks para crear una API desde Django-Rest-Framework , que a su vez van a ser consumidas por el framework de Angular. 

# **Objetivos**
# Objetivo general
>
* El principal objetivo del proyecto es desarrollar un Api desde Django-Rest-Framework para que sea consumida por Angular que es el framework que hemos escogido para que cumpla como cliente.

# Objetivos específicos
>
* Realizar el CRUD de los datos desde el cliente
* Crear una aplicación amigable al usuario
* Manual o guía que permita ayudar a los usuarios e interesados a la instalación de Django-Rest-Framework y al desarrollo de los métodos de cliente de Angular

# **Instalaciones de requisitos**
Las librerias imprescindibles que debemos de tener para que todo se genere y ejecute de manera correcta son python-setuptools y  python-dev , que los podemos instalar con los siguientes comandos:

>
* $sudo apt-get install python-setuptools
* $sudo apt-get  install python-dev

El proyecto fue realizado en un entorno virtual , utilizando virtualenv para la instalacion de todos sus complementos.
# Instalacion de VirtualEnv
Se puede instalar la utilidad virtualenv utilizando el gestor de paquetes de las distribuciones Linux:
>
* $ sudo apt-get install virtualenv python-virtualenv

Para crear un virtualenv simplemente se ejecuta el siguiente comando desde una terminal:
>
* $ virtualenv nombre_entorno

Para activar un virtualenv o entorno virtual, se procesa el archivo bin/activate que se encuentra en la carpeta que se ha creado al ejecutar la utilidad virtualenv:

>
* $ source nombre_entorno/bin/activate

Para desactivar un virtualenv porque se necesita trabajar en otro diferente, por ejemplo, se ejecuta el comando deactivate. No es necesario ir a la carpeta del virtualenv para realizar la operación:
>
* $ deactivate

Después de activarlo, lo único que resta es instalar los paquetes que sean necesarios usando el ejecutable pip que viene por defecto en cada virtualenv creado

>
* $ pip install nombre_paquete

Utilizamos descargas de paquetes como por ejemplo de psycopg2 que es indispensable para poder realizar la conexión a la base de datos Postgres, pero para la correcta instalación de este paqute primero deberiamos ejecutar el siguiente comando.

>
* $sudo apt-get build-dep python-psycopg2
* $pip install psycopg2

Ademas en este enlace http://bit.ly/2jrigUm se encuentra un requirements de los recursos necesarios para que no se produzca ningun fallo, para la instalacion del requirementes solo se necesita ejecutar el siguiente comando , todas estas instalaciones deben de ser dentro del entorno virtual creado anteriormente:

>
* $pip install -r requeriments.txt

# Instalacion de PgAdmin (Base de datos postgres)
Para la instalación de PostgreSQL y pgAdmin usando el Terminal simplemente hay que poner el siguiente comando.
>
* $sudo apt-get install postgresql pgadmin3 
* $sudo -u postgres psql 
* /password

Seguidamente deberas insertar la contraseña de usuario postgres. 
Al finalizar presiona Ctrl+D para cerrar el psql (el terminal que se conecta a PostgreSQL)
por ultimo deberas abrir el pgAdmin III y agregar tu server (local): 
>
* Nombre: escribe el nombre del server que deseas 
* Host: localhost 
* Contraseña: inserta la contraseña que escribiste en el terminal 

La  Base de datos con la que se trabajo en el proyecto de Arquitectura de aplicaciones son datos extraídos por paginas gubernamentales sobre información general(nombre,ciudad,latitud y longitud) de empresas eléctricas , universidades, hospitales públicos , aeropuertos y terminales terrestres del ecuador 
Para realizar la importación de la base de datos simplemente deben de seleccionar una base creada y darle click derecho en el que aparecerán varias opciones entre ellas **import**, al seleccionar import se abrirá una interfaz en la que tendrán que seleccionar el archivo con la extensión .csv , y la codificacion adecuada en nuestro caso UTF8 , y al darle click en finalizar se generara la importación de la base de datos.

# **Django-Rest-Framework**
Para la creacion del proyecto debemos ubicarnos en el home desde la terminal y crear un proyecto esto lo podemos hacer a traves de la sentencia mkdir:

>
* $mkdir Proyecto-ac
* $cd Proyecto-ac
* $django-admin startproject institucion
* $cd institucion

Con esta sentencia estamos creando el proyecto usando django y accediendo al mismo para poder ver los archivos que se han creado , si todo sale bien debemos encontrar dos archivos importantes denominados settings y urls , en los cuales debemos editar para que utilice , en el settings debemos ademas añadir la manera de conectarse a la base de datos postgres , ubicando el nombre de la base , el nombre del proyecto , el usuario , la contraseña y el host.Ademas xiste un error habitual de los navegadores el cual nosotros debemos evitar,es en el settings permiso para que puedan entrar con una lista blanca de urls.

Una vez modificado los urls y settings de la manera correcta insertamos el siguiente comando:

>
* $python manage.py startapp escuela

Con este comando creamos la aplicacion donde encontraremos diferentes archivos que deberemos ir modificando para que funciones de correctamente , al inicio se crearan vacios , en el  models va el modelado que queremos para la aplicacion , tambien tenemos las vistas y hay que agregar dos archivos serializers y urls de la aplicacion .

En el siguiente enlace encontraremos una breve demostracion de como deberian quedar cada uno de los archivos http://bit.ly/2j0KpOX.

A continuacion ejecutaremos un makemigrations de la aplicacion para que nos genere la base de datos y nos funcione sin problemas la aplicacion . Si todo sale bien el siguiente comando seria realizar un migrate para verificar la migracion de la aplicacion , si no se produce ningun error en ninguno de los comandos creamos un superusuario en el que te pedira unos datos como el nombre del usuario , la contraseña y el email.
Los comandos quedarian de la siguiente manera:

>
* $python manage.py makemigrations escuela
* $python manage.py migrate
* $python manage.py createsuperuser

Y listo tenemos nuestra Api realizada en django-rest-framework ahora solo  nos faltaria correr la aplicacion : 

>
* $python manage.py runserver

Se abrirá un enlace para ir a la dirección localhost:8000 , el cual nos avisa de que la aplicación esta corriendo , en localhost:8000/admin podemos administrar los datos de nuestra base y si queremos que al momento de listar no nos salga "Materia Object" debemos ir al models y agregar 

>
def __str__(self):
	return "%s" % (self.title)

Debe estar bien identado debajo de la ultima Class , caso contrario nos saldrá un error de identación.
Tambien podemos acceder a los archivos JSON atraves de los Snippets pero en esta ocasion cada JSON esta ubicado con el nombre de la institucion correspondiente, debemos ir a http://localhost:8000/Terminal/ y podremos observar el JSON de los terminales terrestres del ecuador.

# **Angular**

Para la implementación de angular como cliente del Api creado anteriormente lo principal es descargar apache en el caso que no tengamos:

>
* $sudo apt-get install apache2
* $sudo service apache2 status
* $sudo service apache2 start

Con esos comandos instalamos apache , observamos el estado que tiene y lo inicializamos , ahora creamos una carpeta en el home llamada public_html en los que le daremos permiso a apache para que desde ahi presentemos nuestras aplicaciones web, solo es necesario ejecutar el siguiente comando en la terminal en la carpeta public_html creada anteriormente:

>
* $ sudo a2enmod userdir
* $ service apache2 restart

Ahora trabajaremos dentro de la carpeta public_html , en la que debemos de tener dos carpetas , una es controllers y otra es service , ademas un archivo index.html en el que se ira modificando según convenga para la consumicion de la Api.

En este [enlace](https://github.com/romariobj9/ApiProyecto/tree/master/instituciones) se encuentra las carpetas finales anidadas con un estilo bootstrap e implementadas en el index.html, el index1.html se tomo a consideración de pruebas sin plantillas, sin presentación solo estructura.

La primera carpeta denominada controller posee las funciones que podemos realizar en la aplicación web , la cual nos permite también extraer los datos que ingresa el cliente , así mismo los datos que envía el servicio rest,   y esta está unida a la carpeta de service la que nos permite extraer los valores a partir del Get , añadir datos con Post , modificarlos con Put y eliminarlos con Delete.(Ej:$http.delete(path+nom+id+"/");)

# **Aplicación**





