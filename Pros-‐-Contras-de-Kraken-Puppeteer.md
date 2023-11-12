## Kraken

### Pros (Ventajas)

* La sintaxis y semántica del lenguaje Gherkin para la definición de los escenarios de pruebas es de fácil entendimiento y aplicación para cualquier stakeholder (Desarrollo y Negocio). Asimismo, en base a la definición y patrones establecidos por el lenguaje la codificación cada escenario contempla precondiciones, condiciones y postcondiciones validando el propósito de la funcionalidad.

* Al ejecutar un escenario de prueba es posible en consola ir viendo la trazabilidad de los pasos que va ejecutando informando su estado exitoso o fallido. Cuando es fallido proporciona información útil donde se genera el error y la causa respectivamente de forma que pueda ser solucionado de forma más ágil y exitosa.

* Al ejecutar un escenario de prueba se obtiene información valiosa de la prueba mediante la carpeta de reports donde se guardan las capturas de pantalla de cada paso que se va ejecutando y el reporte final donde se informa el estado de la prueba con sus detalles pertinentes. Este insumo es de gran ayuda en el caso de que se encuentre un error para poder mapear la fuente y los pasos a seguir para solucionar el error de forma exitosa.

* Versatilidad en el uso de ejecuciones de escenarios de pruebas en paralelo permitiendo la comunicación por medio de semaforización de eventos, es decir, un evento notifica al escenario de otra ejecución y viceversa. Esta funcionalidad permite que los escenarios de pruebas sean más robustos y se pueda explorar funcionalidades donde se requiere validar ejecuciones de varios usuarios en simultaneos.

### Contras (Desventajas)

* La instalación de la herramienta Kraken es un poco compleja dado que de entrada requiere conocimiento de la versión de node a utilizar (Ej. Node 16.20.2) y dependencias adicionales necesarias (Ej. Appium). Asimismo, se requiere saber en que path queda instalado Kraken Node para ser invocado al correr un proyecto de este tipo.

* La identificación de elementos, identificadores y clases en el html puede llegar a ser complicado de identificar debido a la estructura de la aplicación web que a la hora de ser buscados por medio de las funciones definidas en Kraken pueden llegarse a no encontrarse o encontrarse multiples veces seleccionando e interactuando con elementos equivocados.

* El no poder establecer un orden de ejecución de los escenarios de pruebas de forma sencilla generar dependencias que pueden afectar a otros escenarios de pruebas en su ejecución o parar la ejecución completa de ejecución. Es por esta razón que es necesario hacer múltiples ejecuciones para determinar que escenarios afectan a otros tomando bastante tiempo y complejidad hasta que la ejecución sea exitosa. 

* La documentación oficial de Kraken no es lo suficientemente rica para la implementación de algunas validaciones necesarias. Es por esta razón que nace la necesidad de buscar herramientas complementarias para poder hacer validaciones más robustas y claras para las pruebas.

## Puppeteer

### Pros (Ventajas)
* **Control amplio sobre el Navegador**
Ofrece un control amplio sobre el navegador, permitiendo acciones como hacer clic, rellenar formularios, navegar entre páginas, entre otras.

* **Capturas de Pantalla**
La capacidad de realizar capturas de pantalla puede ser crucial para el análisis visual y la generación de informes en el contexto de las pruebas E2E.

* **Pruebas Headless**
Puppeteer puede ejecutarse en modo headless, lo que significa que las pruebas pueden realizarse sin una interfaz gráfica, mejorando la velocidad y eficiencia de ejecución.

* **Integración con frameworks**
Puppeteer puede integrarse fácilmente con frameworksde pruebas populares como Jest, Mocha, y otros, facilitando su incorporación en el desarrollo de pruebas E2E.

* **Compatible con Chrome DevTools**
Es compatible con Chrome DevTools, lo que permite un mayor control y una depuración más avanzada de las pruebas, facilitando el proceso de desarrollo.

### Contras (Desventajas)
* **Curva de Aprendizaje:**
Para aquellos que no están familiarizados con las API de navegadores y el entorno headless, puede haber una curva de aprendizaje al principio.

* **Recursos del Sistema:** 
La automatización del navegador puede ser intensiva en recursos, especialmente al ejecutarse en modo headless, lo que podría afectar el rendimiento de las máquinas más lentas o limitadas.

* **Dependencia de la Red:** 
Las pruebas E2E pueden depender de la disponibilidad y estabilidad de la red, ya que interactúan con la aplicación de la misma manera que lo haría un usuario real.

* **Velocidad de Ejecución:** 
Aunque Puppeteer es bastante rápido, el tiempo de ejecución puede variar según la complejidad de las pruebas, velocidad de renderización y la velocidad de la red .
