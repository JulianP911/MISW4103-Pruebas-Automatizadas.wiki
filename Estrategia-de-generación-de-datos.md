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

Para la herramienta de Puppeteer se aplicaron las tres estrategias para la generación de datos en la siguiente proporción:

* **Pool de datos a-priori:** 32 escenarios
* **Pool de datos (pseudo) aleatorio dinámico:** 11 escenarios
* **Escenario aleatorio:** 18 escenarios


Para la generación de datos se creó una clase <code>valueGenerator.js</code> la cual contiene todos los métodos para la generación de datos, por lo que si en el escenario se necesita un dato se llama al método correspondiente de esta clase y allí se genera dependiendo de la estrategia utilizada para el caso.

### Pool de datos a-priori
Los datos para esta estrategia se componen de los datos definidos en código y los que se leen de archivos CSV (generados con mokaroo). Se tienen 6 archivos CSV con datos a priori que fueron generados con Mokaroo, se encuentran en la carpeta [mokarooCSV](https://github.com/JulianP911/Pruebas-Automatizadas/tree/main/Semana%207/PuppeteerGhost5-71/PuppeteerTester/mockarooCSV) y corresponden a <code>carList.csv</code>,<code>descriptions.csv</code>,<code>longStrings.csv</code>,<code>randomCharacters.csv</code>,<code>youtubeList.csv</code>,<code>youtubeRandom.csv</code>. Con base en lo anterior, por cada paso donde se requiere un dato a-prior este llama al método correspondiente de la clase [ValueGenerator](https://github.com/JulianP911/Pruebas-Automatizadas/blob/main/Semana%207/PuppeteerGhost5-71/PuppeteerTester/valueGenerator.js) donde se retorna el valor que está definido en el código o lo lee de su CSV correspondiente. A continuación, se muestra un ejemplo de cómo es consultado el valor en un paso:

* **Muestra de los datos:**
<img width="400" alt="Screenshot 2023-11-25 at 6 26 38 PM" src="https://github.com/JulianP911/Pruebas-Automatizadas/assets/60227230/be5e2dc3-8c56-4cb3-ad9d-94c5d697956b">

[Ejemplo archivo CSV](https://github.com/JulianP911/Pruebas-Automatizadas/blob/main/Semana%207/PuppeteerGhost5-71/PuppeteerTester/mockarooCSV/carList.csv)
* **Consumo de los datos a-priori en un paso:**
<img width="400" alt="Screenshot 2023-11-25 at 6 26 38 PM" src="https://github.com/JulianP911/Pruebas-Automatizadas/assets/60227230/07c0d701-b546-4f97-b95a-312c0475872f">


### Pool de datos (pseudo) aleatorio dinámico

Para la estrategia de generación de datos (pseudo) aleatorio dinámico, se crearon en Mockaroo cuatro esquemas: Title_description, Title_description_edit, Title_description_blank_title, Title_description_blank_title_edit,  con sus respectivos atributos necesarios para los escenarios definidos. Una vez teniendo los esquemas, se crearon los endpoints necesarios para el consumo de los datos dinámicos mediante la opción de mocks api obteniendo: GET /title_description.json, GET /title_description_edit.json, GET /title_description_blank_title_edit.json y GET /title_description_blank_title.json. Teniendo este acondicionamiento listo de generación de datos (pseudo) aleatorio dinámico, se definió en el archivo <code>valueGenerator.js</code> una función <code>generateDataAPI(url)</code> la cual consume el endpoint necesario entorno al escenario. A continuación, se muestra un ejemplo de cómo se obtienen los datos dinámicos y cómo son consumidos en los pasos de un escenario:

* **Esquemas definidos en Mockaroo:**

<img width="300" alt="Screenshot 2023-11-25 at 6 26 38 PM" src="https://github.com/JulianP911/Pruebas-Automatizadas/assets/60227230/ec190e16-91ff-4d77-8b8d-74be42cf4d58">

* **Endpoints definidos en Mocakaroo:**

<img width="300" alt="Screenshot 2023-11-25 at 6 26 38 PM" src="https://github.com/JulianP911/Pruebas-Automatizadas/assets/60227230/2abea78d-bcea-48de-b5cf-a91d877f4b46">

* **Función para consumir el servicio requerido en el escenario:**

<img width="300" alt="Screenshot 2023-11-25 at 6 44 36 PM" src="https://github.com/JulianP911/Pruebas-Automatizadas/assets/60227230/52a5ed74-b6b4-4be4-94e0-c8135dab4333">
<img width="300" alt="Screenshot 2023-11-25 at 6 45 06 PM" src="https://github.com/JulianP911/Pruebas-Automatizadas/assets/60227230/5c5cbd7b-88b4-40ac-81d5-34654f3b0042">


* **Paso donde se utiliza el dato dinámico:**

<img width="400" alt="Screenshot 2023-11-25 at 6 46 11 PM" src="https://github.com/JulianP911/Pruebas-Automatizadas/assets/60227230/a12cb425-e798-466b-a569-f02158b13740">

### Escenario aleatorio

Para la estrategia de generación de datos aleatorio, se utilizó la librería de faker la cuál permite generar datos aleatorios de cualquier tipo. Para los escenarios donde se utilizó este tipo de generación de datos se realizaron diferentes configuraciones para ser lo más asertivos con la realidad del dato que puede ser utilizado en los campos con base al contexto. A continuación, se muestra un ejemplo de cómo se realiza el uso de la librería dentro de <code>ValueGenerator</code>:

* **Paso donde se utiliza un dato aleatorio con la librería faker:**

<img width="400" alt="Screenshot 2023-11-25 at 6 58 53 PM" src="https://github.com/JulianP911/Pruebas-Automatizadas/assets/60227230/cef7b818-0f5d-438c-91a4-dde3c22bf20d">

