# Herramientas para Regresión Visual
##  Resemble 
             
| Ventajas	| Desventajas |
|---------------|-------------|
|Amplia documentación	| No se permite parametrizar un % de tolerancia o incertidumbre para calificar diferencias |
|Fácil instalación y ejecución|	Se debe garantizar un correcto match de los escenarios after/before para coincidir correctamente comparaciones |
|Flexible a la hora de personalizar el reporte html. Se puede integrar con varias herramientas de pruebas basadas en JS. | Podría ser mejor su análisis si pudiera evaluar por componentes como tal, es decir, notar cambios en menus, color de botones, entre otros, sin tener que coincidir en la ubicación en cada imagen.|
|Rápida ejecución y validación de los escenarios de regresión visual|| 
|Curva de aprendizaje corta	| |
|Permite ser exportado en varios proyectos dada su naturaleza de ser una librería. | |

###  Backstop 

| Ventajas |	Desventajas |
|----------|----------------|
|Muy fácil de instalar. |Difícil de extender para crear nuevas funcionalidades.|
|Los parámetros de ejecución son bastante sencillos de comprender. 	| No existe una API como tal, toda la configuración esta centralizada en un archivoJSON.|
| Los reportes generados traen la información que necesitamos.  | Trae errores de forma nativa en su ejecución, por ejemplo tener que usar backstop approve porque no existen referencias. A pesar, que indicamos cuál es la dirección de referencia |	
| Curva de aprendizaje corta	| Debe ser interpretado caso por caso por un humano. Resalta las diferencias pero después requiere un análisis más profundo. |