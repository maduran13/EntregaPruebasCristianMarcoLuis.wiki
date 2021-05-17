## Instalación de dependencias <br>

``` ✔️ Node JS y NPM: disponible para descargar en https://nodejs.dev/ .Normalmente Node incluye NPM ``` <br>
``` ✔️ Resemble: npm install resemblejs ```
``` ✔️ PlayRight: npm install playwright ```

## Estructura del proyecto
En la raíz  de la carpeta encontrará una carpeta __*Resemlble*__: siguientes archivos con las siguientes funcionalidades. <br>
``` 📂 resemble_MD/EntregaSemana6  > Carpeta que contiene los screenshots, scripts y reportes de escenarios de ghost de funcionaliades del modulo integraciones``` <br>
``` 📂 resemble_LC/EntregaSemana6  > Carpeta que contiene los screenshots, scripts y reportes de escenarios de ghost de funcionaliades de los modulos de tags, posts, pages, y schedule post ``` <br>


## Comando de ejecución
Situarse dentro de la carpeta deseada a probar determinada funcionalidad, abril una terminal donde sea posible ejecutar comandos de node. **Indispensable contar con los screenshot de cada versión en las carpetas v1 y v2**<br>
``` 🏃‍♀️ node index.js ``` 

## Qué hace el script? 
   1) Primero el script leerá los escenarios de regresión a validar por medio de los archivos config.json
   2) Posterior va a localizar los archivos dentro de cada carpeta de screenshots de las versiones de Ghost 4.4.0 y 3.42.5 <br>
   3) Resemble se encargará de hacer la comparación visual del after/before de la versión para generar una imagen diff <br>
   4) Estas imágenes de comparación son almacenadas y utilizadas para generar un reporte visual. <br>
   5) El reporte queda ubicado en : __/results/report.html__ <br>
