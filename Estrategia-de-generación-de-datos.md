En base a los objetivos planteados para la semana 7 entorno a la generación de datos para pruebas automatizadas, se detalla a continuación las estrategias utilizadas para cada herramienta con el fin de comprender como fueron aplicadas a los escenarios de pruebas definidos (124 escenarios). 

**Importante:** Se recomienda revisar la página donde están listado los escenarios correspondientemente.

## Kraken

Para la herramienta de Kraken se aplicaron las tres estrategias para la generación de datos en la siguiente proporción:

* **Pool de datos a-priori:** 21 escenarios
* **Pool de datos (pseudo) aleatorio dinámico:** 18 escenarios
* **Escenario aleatorio:** 21 escenarios

### Pool de datos a-priori

Para la estrategia de generación de datos a-priori, se adjunto al archivo <code>properties.json</code> un conjunto de datos definidos de forma previa en base a la definición de los escenarios establecidos. En base a lo anterior, por cada paso donde se requiere un dato a-prior este es leído del archivo mediante el acceso por llaves para obtener el valor. A continuación, se muestra un ejemplo de como es consultado el valor en un paso:

* **Muestra de los datos:**
<img width="460" alt="Screenshot 2023-11-25 at 6 26 11 PM" src="https://github.com/JulianP911/Pruebas-Automatizadas/assets/60160654/bf2432af-1bb6-4ede-b555-5beb4f1cabd6">

* **Consumo de los datos a-priori en un paso:**
<img width="460" alt="Screenshot 2023-11-25 at 6 26 38 PM" src="https://github.com/JulianP911/Pruebas-Automatizadas/assets/60160654/94be42d1-83a1-442f-ab68-5548d8b31e44">

### Pool de datos (pseudo) aleatorio dinámico

Para la estrategia de generación de datos (pseudo) aleatorio dinámico, se creo en mokaroo

### Escenario aleatorio

Para la estrategia de generación de datos aleatorio, se utilizo la librería de faker 

## Puppeteer