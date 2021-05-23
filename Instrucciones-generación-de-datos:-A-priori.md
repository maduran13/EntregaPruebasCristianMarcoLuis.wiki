Utilizamos la herramienta faker para generar datos previos a nuestra ejecución. 

Es indispensable tener instalado [nodejs](https://nodejs.org/es/). Posteriormente, abrir la terminal en la carpeta para cada caso y realizar un ```npm install```

``` En la carpeta kraken/krakendatapool y cypress junto con nuestros escenarios se podrá encontrar nuestros escenarios a priori```

Para el caso de Kraken el script(index.js) se encarga de generar los archivos con extensión feature. En el caso de Cypress se lee el archivo y se utiliza en la ejecución mediante el llamado de una posición aleatoria de nuestro arreglo creado previo a la ejecución.

``` En este caso se usa el script index.js El cual será ejecutado para generar los archivos para las respectivas funcionalidades en kraken.```

Posteriormente, el resultado que tendremos son los archivos .feature que tienen nuestros escenarios. 

``` En el caso de cypress la ejecución de las funciones esta en los mismos escenarios. Por lo tanto, ejecutando cypress open y luego correr los tests.Estará ya habilitado la data proveniente del arreglo creado a priori```