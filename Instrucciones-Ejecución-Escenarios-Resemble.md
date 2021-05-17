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

## Detallemos el archivo config.json
```
{
    "url":"http://localhost:2638",
    "browsers":["chromium", "webkit", "firefox"],
    "scenarios" : [
        {"name":"create_int","takes":3},
        {"name":"add_hook","takes":4},
        {"name":"edit_int","takes":2},
        {"name":"del_int","takes":3}
    ],
    "versionGhost1":"3.42.5",
    "versionGhost2":"4.4.0",
    "fileSpecVersionGhost1":"ghost_integrations_3_42.spec.js",
    "fileSpecVersionGhost2":"ghost_integrations_4_4.spec.js",
    "options":{
        "output": {
            "errorColor": {
                "red": 255,
                "green": 0,
                "blue": 255
            },
            "errorType": "movement",
            "largeImageThreshold": 1200,
            "useCrossOrigin": false,
            "outputDiff": true
        },
        "scaleToSameSize": true,
        "ignore": "less"
    },
    "viewportHeight":600, 
    "viewportWidth":800
}
```
   1) scenarios: En este espacio se especificara cada uno de los escenarios, con su nombre y número de pasos o screenshots tomados.
   2) versionGhost1: Version 1 a comparar. (String separado por puntos)
   3) versionGhost2: Version 2 a comparar. (String separado por puntos)
   4) fileSpecVersionGhost1: Nombre del archivo creado en Cypress para realizar las pruebas de la Version 1 a evaluar.
   5) fileSpecVersionGhost2: Nombre del archivo creado en Cypress para realizar las pruebas de la Version 2 a evaluar.

Estos parámetros están ligados al diseño de las pruebas, dado que se facilita traer la carpeta de screenshoots creada desde cypress.