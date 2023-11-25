En base a los objetivos planteados para la semana 7 entorno a la generación de datos para pruebas automatizadas, se detalla a continuación las estrategias utilizadas para cada herramienta con el fin de comprender como fueron aplicadas a los escenarios de pruebas definidos (124 escenarios). 

**Importante:** Se recomienda revisar la página donde están listado los escenarios correspondientemente con su respectiva estrategia de generación de datos.

## Kraken

Para la herramienta de Kraken se aplicaron las tres estrategias para la generación de datos en la siguiente proporción:

* **Pool de datos a-priori:** 21 escenarios
* **Pool de datos (pseudo) aleatorio dinámico:** 18 escenarios
* **Escenario aleatorio:** 21 escenarios

### Pool de datos a-priori

Para la estrategia de generación de datos a-priori, se adjunto al archivo <code>properties.json</code> un conjunto de datos definidos de forma previa en base a la definición de los escenarios establecidos. En base a lo anterior, por cada paso donde se requiere un dato a-prior este es leído del archivo mediante el acceso por llaves para obtener el valor. A continuación, se muestra un ejemplo de como es consultado el valor en un paso:

* **Muestra de los datos:**
<img width="400" alt="Screenshot 2023-11-25 at 6 26 11 PM" src="https://github.com/JulianP911/Pruebas-Automatizadas/assets/60160654/bf2432af-1bb6-4ede-b555-5beb4f1cabd6">

* **Consumo de los datos a-priori en un paso:**
<img width="400" alt="Screenshot 2023-11-25 at 6 26 38 PM" src="https://github.com/JulianP911/Pruebas-Automatizadas/assets/60160654/94be42d1-83a1-442f-ab68-5548d8b31e44">

### Pool de datos (pseudo) aleatorio dinámico

Para la estrategia de generación de datos (pseudo) aleatorio dinámico, se creo en Mockaroo tres esquemas: member, tag y user con sus respectivos atributos necesarios para los escenarios definidos. Una vez teniendo los esquemas, se crearon los endpoints necesarios para el consumo de los datos dinámicos mediante la opción de mocks api obteniendo: GET /member.json, GET /tag.json y GET /user.json. Teniendo este acondicionamiento listo de generación de datos (pseudo) aleatorio dinámico, se definió en el archivo <code>steps.json</code> una función <code>getDataDynamic(schema)</code> la cual consume el endpoint necesario entorno al escenario a ejecutar por medio del uso de la librería de axios para realizar el consumo de servicio. Al momento que se corre el escenario en las precondiciones (Given) se adiciona un paso que se encarga de invocar la función y cargar los datos dinámicos que se van a utilizar en la prueba correspondiente. A continuación, se muestra un ejemplo de como se obtiene los datos dinámicos y como son consumidos en los pasos de un escenario:

* **Esquemas definidos en Mockaroo:**

<img width="400" alt="Screenshot 2023-11-25 at 6 26 38 PM" src="https://github.com/JulianP911/Pruebas-Automatizadas/assets/60160654/c612f368-695e-4b82-826f-77f05598c394">

* **Endpoints definidos en Mocakaroo:**

<img width="400" alt="Screenshot 2023-11-25 at 6 26 38 PM" src="https://github.com/JulianP911/Pruebas-Automatizadas/assets/60160654/91a354d6-a7d1-401d-9eea-56c1c9b971ec4">

* **Función para consumir el servicio en base al esquema requerido en el escenario:**

<img width="400" alt="Screenshot 2023-11-25 at 6 44 36 PM" src="https://github.com/JulianP911/Pruebas-Automatizadas/assets/60160654/67893b31-4262-46c8-bb08-26a18c6b50f2">

* **Paso para la lectura de los datos dinámicos:**

<img width="400" alt="Screenshot 2023-11-25 at 6 45 06 PM" src="https://github.com/JulianP911/Pruebas-Automatizadas/assets/60160654/16c7a34a-b5cc-4260-836f-5358dacde445">

* **Paso donde se utiliza el dato dinámico:**

<img width="400" alt="Screenshot 2023-11-25 at 6 46 11 PM" src="https://github.com/JulianP911/Pruebas-Automatizadas/assets/60160654/796c7646-dac7-4459-a23a-be242a00c93c">

### Escenario aleatorio

Para la estrategia de generación de datos aleatorio, se utilizo la librería de faker la cuál permite generar datos aleatorios de cualquier tipo ya se sea un palabra, un párrafo, un dato categórico, un número, entre otras. Para los escenarios donde se utilizó este tipo de generación de datos se realizaron diferentes configuraciones para ser lo más asertivos con la realidad del dato que puede ser utilizado en los campos en base al contexto. A continuación, se muestra un ejemplo de como se realiza el uso de la librería para un paso dentro de un escenario:

* **Paso donde se utiliza un dato aleatorio con la librería faker:**

<img width="400" alt="Screenshot 2023-11-25 at 6 58 53 PM" src="https://github.com/JulianP911/Pruebas-Automatizadas/assets/60160654/242908d0-4601-4abb-92b4-fdd16f0d5e2c">

## Puppeteer