### Entrega semana 7

El objetivo de esta semana es evaluar los mecanismos de validación de datos en nuestros formularios y el manejo de entradas inválidas. 

## Código
Para el caso de cypress fueron creados los [nuevos escenrios](https://github.com/maduran13/PruebasE2E/tree/master/Cypress/cypress/integration) para los datos aleatorios durante la ejecución y la utilización de DataPool

Para el caso de kraken fueron creados los [nuevos escenarios](https://github.com/maduran13/PruebasE2E/tree/master/Kraken/KrakenMobile-1.0.9/proyecto5/features) con los prefijos datagen. Adicionalmente, creamos un [script](https://github.com/maduran13/PruebasE2E/tree/master/Kraken/krakendatapool)que  a partir de un datapool nos generá los archivos .feature que serán leídos posteriormente. 

## Estrategias Usadas

Datos A Prior: Utilizamos la herramienta faker para generar un arreglo con los datos que necesitamos. Posteriormente. para el caso de cypress usamos una función dentro del escenario de prueba y kraken realizamos un script que se encarga de crear los archivos.feature


Pool de datos: Utilizamos la herramienta Mockaroo para generar data consistente. Luego, realizamos una lectura del archivo.json generado por la plataforma. Posteriormente, para el caso de cypress usamos una función dentro del escenario de prueba y kraken realizamos un script que se encarga de crear los archivos.feature

Escenario Aleatorio: Utilizamos faker en cypress y kraken mediante sus respectivas librerías. En Cypress un ejemplo de función es faker.name.function() y en kraken utilizamos $name o $email