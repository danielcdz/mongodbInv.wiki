# Cómo utilizar MongoDB con Codeigniter
 Para poder utilizar MongoDb con Codeigniter debemos realizar estos pasos:
1. Instalar MongoDB en nuestra computadora.
2. Instalar los drivers de MongoDB para PHP respectivos.
3. Instalar la librería de MongoDB y su configuración en nuestras carpetas de proyecto de Codeigniter.

# Instalar MongoDB en nuestra computadora.
Para instalar MongoDB en nuestra computadora debemos ir a la página oficial de [MongoDB](https://www.mongodb.com/try/download/community) y descargar la versión que deseemos utilizar. Para este proyecto se tomó la versión 4.2.8 con el formato MSI.
Después de descargar esto solo debemos abrir el instalador y seguir los pasos de instalación.
 **Para una mejor visualización de los datos se puede descargar de manera opcional [Compass de MongoDB](https://www.mongodb.com/products/compass).**

# Instalar los drivers de MongoDB para PHP.
Debemos ingresar al siguiente [link](https://pecl.php.net/package/mongodb) seleccionar la versión que deseemos en las letras DLL, posterior a esto seleccionaremos la versión de PHP que estemos utilizando.
Se descargará un archivo .zip, el cual contendrá nuestros drivers. Debemos proceder a copiar y pegarlos en nuestra carpeta ext de PHP. Una vez hecho esto debemos ingresar al archivo php.ini y agregar las extensiones de nuestros drivers.

# Instalar la librería de MongoDB para Codeigniter
Debemos ingresar a este [repositorio ](https://github.com/intekhabrizvi/codeigniter-mongodb-library) de GitHub y descargar el proyecto.
El proyecto contiene una carpeta llamada **application** dentro de esta carpeta se encuentran las carpetas libraries y config, debemos copiar los archivos que se encuentran en estas carpetas y pegarlos en las mismas carpetas de nuestro proyecto.
Además debemos abrir el archivo config/autoload.php y añadir lo siguiente  'mongo_db' en el arreglo `$autoload['libraries']` .

# Librería
Esta librería posee algunos métodos que facilitan su uso y nos ayudan a manipular la información de nuestras colecciones en nuestra base de datos de MongoDB, en este [link](https://github.com/bcit-ci/CodeIgniter/wiki/Using-MongoDB-in-Codeigniter#select-method) podemos ver algunos de ellos y una breve explicación.