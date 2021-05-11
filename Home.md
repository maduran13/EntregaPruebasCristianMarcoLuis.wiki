# Herramientas para automatización E2E

##  Cypress
             
| Ventajas	| Desventajas |
|---------------|-------------|
|Amplia documentación	| Problemas de redirección |
|Fácil instalación y ejecución|	Falta de un mecanismo de detección de eventos (se debe usar un cy.wait) |
|Permite la toma de screen shots y grabaciones de la ejecución	| El patron PageObject no es algo nativo o que se force a usar, y se tiende a acoplar la interface con los escenarios de prueba |
|Permite correr los test de forma headless ideal para ejecuciónes sin navegador, ahorrando recursos e ideal ejecutarlos en un flujo jenkins |	Toma mas tiempo escribir un escenario de prueba| 
|Curva de aprendizaje corta	| En caso que la interfaz cambie, bien sea en el nombre de los elementos o el contenido, estas se pueden ver afectadas si se usa xpath o referencias muy "estáticas".|

###  Kraken

| Ventajas |	Desventajas |
|----------|----------------|
|La escritura de escenarios en lenguaje natural y los step-definitios por defecto facilitan la construción del test |	La instalación del ambiente es algo compleja vs otros framework|
|Nativamente esta implementando el patron GivenWhenThen	| Desconocimiento de Ruby nos impide crear casos de prueba más elaborados |
| Es robusta a la hora de hacer redirección |	Es una herramienta reciente. Por lo tanto, su comunidad es poca a la hora de buscar errores |
| Nos permite crear una documentación ejecutable y narrativa. | En caso que la interfaz cambie, bien sea en el nombre de los elementos o el contenido, estas se pueden ver afectadas si se usa xpath o referencias muy "estáticas".|	
| Curva de aprendizaje corta	| |