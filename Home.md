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

