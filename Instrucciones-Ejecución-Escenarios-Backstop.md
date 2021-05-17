## Instalación de dependencias <br>

``` ✔️ Node JS y NPM: disponible para descargar en https://nodejs.dev/ .Normalmente Node incluye NPM ``` <br>
``` ✔️ BackstopJS: npm install -g backstopjs ```


## Estructura del proyecto
En la raíz  de la carpeta encontrará los siguientes archivos con las siguientes funcionalidades. <br>
``` ⚙️ index.js > Punto de entrada a la aplicación al script ``` <br>
``` 📂 v1  > Carpeta que contiene los screenshots de la versión 1``` <br>
``` 📂 v2  > Carpeta que contiene los screenshots de la versión 2``` <br>
``` 📂 backstop_data > Contiene la información y los resultados de las ejecuciones. Si no existe la carpeta se creará automáticamente después de iniciar e el script ```<br>

## Comando de ejecución
Situarse dentro de la carpeta de los escenarios de Backstop y abril una terminal donde sea posible ejecutar comandos de node. **Indispensable contar con los screenshot de cada versión en las carpetas v1 y v2**<br>
``` 🏃‍♀️ node index o node index.js ``` 

## Qué hace el script? 
   1) Primero va localizar los archivos dentro de cada carpeta v1 y v2 <br>
   2) Va ejecutar backstop  test, como evidenciamos en el tutorial este comando nos genera unas alertas. Aparecerá el navegador con solo una imagen y 
   solicitando una referencia. <br>
   3) Va ejecutar el comando backstop approve para que el paso anterior se convierta en la referencia.<br>
   4) Realiza las operaciones necesarias  para preparar el siguiente comando. <br>
   5) Va ejecutar backstop test y nos va aparecer los resultados <br>
## Post ejecución
Se puede encontrar los reportes en backstop_data> html_report > index.html

## Curiosidades
Todas las imágenes fueron cargadas en github pages para facilitar su consumo. https://github.com/CLAD741/scripthw y las urls varian dependiendo la versión y el nombre. Ej: host/version/nombreimg.png****