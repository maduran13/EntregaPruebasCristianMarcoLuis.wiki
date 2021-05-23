Utilizamos la herramienta Mockaroo para generar datos consistentes y estrechamente relacionados para nuestro datapool. 

Es indispensable tener instalado [nodejs](https://nodejs.org/es/). Posteriormente, abrir la terminal en la carpeta para cada caso y realizar un ```npm install```

``` En la carpeta kraken/krakendatapool y cypress junto con nuestros escenarios se podrá encontrar un archivo MOCK_DATA.json el cuál será leído por nuestro javascript```

Para el caso de Kraken el script(indexdatapool.js) se encarga de generar los archivos con extensión feature. En el caso de Cypress se lee el archivo y se utiliza en la ejecución mediante el llamado de una posición aleatoria de nuestro arreglo de MOCK_DATA.

``` En este caso se usa el script indexdatapool.js El cual será ejecutado para generar los archivos con prefijo mock en kraken.```

Posteriormente, el resultado que tendremos son los archivos .feature que tienen nuestros escenarios. 

``` En el caso de cypress la ejecución de las funciones esta en los mismos escenarios. Por lo tanto, ejecutando cypress open y luego correr los tests.Estará ya habilitado la data proveniente del Mock```