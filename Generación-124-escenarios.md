A continuación se presenta la descripción de como fueron generados los escenarios implementados, para una mejor visualización ingresar al excel: [Escenarios de prueba](https://uniandes-my.sharepoint.com/:x:/r/personal/lh_cabra_uniandes_edu_co/Documents/Escenarios%20pruebas.xlsx?d=w2f5ee43ae43240b683d1e6ff71b236f7&csf=1&web=1&e=GkvBIo)

Para cada uno de los casos los pasos correspondientes de Given When Then se encuentran en la documentación de cada escenario dentro del código (Pupeteer) y en la estructura del código (Kraken).
Las estrategías utilizadas se encuentran detalladas en : [**Estrategia de generación de datos**](https://github.com/JulianP911/Pruebas-Automatizadas/wiki/Estrategia-de-generaci%C3%B3n-de-datos)
|ID|Escenario|Datos|Método de generación de datos|P/N|
|:----|:----|:----|:----|:----|
|1|Como usuario administrador creo un nuevo post para publicarlo en el sitio web|Título y descripción correctos|Mockaroo (API) - Pseudo aleatorio|Positivo|
|2| |Sin titulo y con descripción |Mockaroo (API) - Pseudo aleatorio|Positivo|
|3| |Campos vacios|Apriori|Negativo|
|4| |Campos muy largos (15000 caracteres)|Mockaroo (CSV)- Apriori|Negativo|
|5| |Campos solo con caracteres especiales|Mockaroo (CSV)- Apriori|Positivo|
|6|Como usuario administrador creo un nuevo borrador de post para el sitio web|Título y descripción correctos|Mockaroo (API) - Pseudo aleatorio|Positivo|
|7| |Sin titulo y con descripción |Mockaroo (API) - Pseudo aleatorio|Positivo|
|8| |Campos vacios|Apriori|Negativo|
|9| |Campos muy largos (15000 caracteres)|Mockaroo (CSV)- Apriori|Negativo|
|10| |Campos solo con caracteres especiales|Mockaroo (CSV)- Apriori|Negativo|
|11|Como usuario administrador creo un nuevo post con publicación programada|Con fecha futura|faker|Positivo|
|12| |Con fecha pasada|faker|Negativo|
|13| |Con formato incorrecto|faker|Negativo|
|14| |Con fecha incorrecta (ej. mes >12)|Apriori|Negativo|
|15|Como administrador le cambio la fecha a un post ya publicado|Con fecha futura|faker|Negativo|
|16| |Con fecha pasada|faker|Positivo|
|17| |Con formato incorrecto|faker|Negativo|
|18| |Con fecha incorrecta (ej. mes >12)|Apriori|Negativo|
|19|Como usuario administrador edito un post creado previamente de mis borradores|Título y descripción correctos|Mockaroo (API) - Pseudo aleatorio|Positivo|
|20| |Sin titulo y con descripción |Mockaroo (API) - Pseudo aleatorio|Positivo|
|21| |Campos vacios|Apriori|Positivo|
|22| |Campos muy largos (15000 caracteres)|Mockaroo (CSV)- Apriori|Negativo|
|23| |Campos solo con caracteres especiales|Mockaroo (CSV)- Apriori|Positivo|
|24|Como administrador le cambio la url a un post|Campo vacio|Apriori|Negativo|
|25| |Caracteres especiales|Mockaroo (CSV)- Apriori|Negativo|
|26| |Campos muy largos (15000 caracteres)|Mockaroo (CSV)- Apriori|Positivo|
|27| |Campo correcto|faker|Positivo|
|28| |Creo dos posts con la misma url|faker|Negativo|
|29| |Ghost (palabra protegida)|Apriori|Negativo|
|30|Como administrador le agrego una url de youtube a un post|Inicia por www.youtube.com/|Mockaroo (CSV)- Apriori|Negativo|
|31| |Aleatorio|faker|Negativo|
|32| |Videos reales|Apriori|Positivo|
|33|Como usuario administrador creo un nuevo page para publicarlo en el sitio web|Título y descripción correctos|Mockaroo (API) - Pseudo aleatorio|Positivo|
|34| |Sin titulo y con descripción |Mockaroo (API) - Pseudo aleatorio|Negativo|
|35| |Campos vacios|Apriori|Negativo|
|36| |Campos muy largos (15000 caracteres)|Mockaroo (CSV)- Apriori|Negativo|
|37| |Campos solo con caracteres especiales|Mockaroo (CSV)- Apriori|Negativo|
|38|Como usuario administrador creo un nuevo borrador de page para el sitio web|Título y descripción correctos|Mockaroo (API) - Pseudo aleatorio|Positivo|
|39| |Sin titulo y con descripción |Mockaroo (API) - Pseudo aleatorio|Negativo|
|40| |Campos vacíos|Apriori|Negativo|
|41| |Campos muy largos (15000 caracteres)|Mockaroo (CSV)- Apriori|Negativo|
|42| |Campos solo con caracteres especiales|Mockaroo (CSV)- Apriori|Negativo|
|43|Como usuario administrador creo un nuevo page con publicación programada|Con fecha futura|faker|Positivo|
|44| |Con fecha pasada|faker|Negativo|
|45| |Con formato incorrecto|faker|Negativo|
|46| |Con fecha incorrecta (ej. mes >12)|Apriori|Negativo|
|47|Como usuario administrador edito un page creado previamente de mis borradores|Título y descripción correctos|Mockaroo (API) - Pseudo aleatorio|Positivo|
|48| |Sin titulo y con descripción |Mockaroo (API) - Pseudo aleatorio|Negativo|
|49| |Campos vacíos|Apriori|Negativo|
|50| |Campos muy largos (15000 caracteres)|Mockaroo (CSV)- Apriori|Negativo|
|51| |Campos solo con caracteres especiales|Mockaroo (CSV)- Apriori|Negativo|
|52|Como administrador le cambio la url a un page|Campo vacío|Apriori|Negativo|
|53| |Caracteres especiales|Mockaroo (CSV)- Apriori|Negativo|
|54| |Campos muy largos (15000 caracteres)|Mockaroo (CSV)- Apriori|Positivo|
|55| |Campo correcto|faker|Positivo|
|56| |Creo dos pages con la misma url|faker|Negativo|
|57| |Ghost (palabra protegida)|Apriori|Negativo|
|58|Como administrador le cambio la fecha a un page ya publicado|Con fecha futura|faker|Negativo|
|59| |Con fecha pasada|faker|Positivo|
|60| |Con formato incorrecto|faker|Negativo|
|61| |Con fecha incorrecta (ej. mes >12)|Apriori|Negativo|
|62|Como administrador le agrego una url de youtube a un page|Inicia por www.youtube.com/|Mockaroo (CSV)- Apriori|Negativo|
|63| |Aleatorio|faker|Negativo|
|64| |Videos reales|Apriori|Positivo|
|65|Como usuario administrador creo un nuevo member para suscribirlo al contenido del sitio web |Nombre, email y nota validos|A-priori|Positivo|
|66| |Sin nombre ni nota pero con email valido|A-priori|Positivo|
|67| |Nombre, email y nota invalidos|A-priori|Negativo|
|68| |Campos muy largos (15000 caracteres)|A-priori|Negativo|
|69| |Campos solo con caracteres especiales|A-priori|Negativo|
|70| |Campos vacíos|A-priori|Negativo|
|71|Como usuario administrador creo un nuevo tag|Nombre, descripción y color validos|A-priori|Positivo|
|72| |Sin nombre pero con descripción y color|A-priori|Negativo|
|73| |Nombre, descripción y color invalidos|A-priori|Negativo|
|74| |Campos muy largos (15000 caracteres)|A-priori|Negativo|
|75| |Campos solo con caracteres especiales|A-priori|Negativo|
|76| |Campos vacíos|A-priori|Negativo|
|77|Como usuario administrador creo un nuevo tag con Meta data|Meta titulo, descripción y url validos|A-priori|Positivo|
|78| |Con formato invalido url|A-priori|Negativo|
|79| |Campos muy largos (15000 caracteres)|A-priori|Negativo|
|80|Como usuario administrador creo un nuevo tag con X card|X titulo y descripción validos|A-priori|Positivo|
|81| |Campos muy largos (15000 caracteres)|A-priori|Negativo|
|82| |Sin X titulo pero con X descripción|A-priori|Negativo|
|83|Como usuario administrador creo un nuevo tag con Facebook card|Facebook titulo y descripción validos|A-priori|Positivo|
|84| |Campos muy largos (15000 caracteres)|A-priori|Negativo|
|85| |Sin Facebook titulo pero con descripción|A-priori|Negativo|
|86|Como usuario administrador edito un member para suscribirlo al contenido del sitio web |Nombre, email y nota validos|Mockaroo|Positivo|
|87| |Sin nombre ni note pero con email valido|Mockaroo|Positivo|
|88| |Nombre, email y nota invalidos|Mockaroo|Negativo|
|89| |Campos muy largos (15000 caracteres)|Mockaroo|Negativo|
|90| |Campos solo con caracteres especiales|Mockaroo|Negativo|
|91| |Campos vacíos|Mockaroo|Negativo|
|92|Como usuario administrador edito un tag|Nombre, descripción y color validos|Mockaroo|Positivo|
|93| |Sin nombre pero con descripción y color|Mockaroo|Negativo|
|94| |Nombre, descripción y color invalidos|Mockaroo|Negativo|
|95| |Campos muy largos (15000 caracteres)|Mockaroo|Negativo|
|96| |Campos solo con caracteres especiales|Mockaroo|Negativo|
|97| |Campos vacíos|Mockaroo|Negativo|
|98|Como usuario administrador edito la información de mi perfil|Ubicación, sitio web, facebook y bio validos|Mockaroo|Positivo|
|99| |Sin ubicación ni sitio web pero con facebook y bio valores|Mockaroo|Positivo|
|100| |Ubicación, sitio web, facebook y bio invalidos|Mockaroo|Negativo|
|101| |Campos muy largos (15000 caracteres)|Mockaroo|Negativo|
|102| |Campos solo con caracteres especiales|Mockaroo|Negativo|
|103| |Campos vacíos|Mockaroo|Negativo|
|104|Como usuario administrador realizo el cambio de contraseña de mi perfil|Contraseña vieja correcta pero nueva contraseña incorrecta|Faker|Negativo|
|105| |Campos de contraseña vieja y nueva inválidos|Faker|Negativo|
|106| |Campos vacíos|Faker|Negativo|
|107|Como usuario administrador edito titulo y descripción del sitio web|Titulo y descripción validos|Faker|Positivo|
|108| |Sin titulo pero con descripción|Faker|Positivo|
|109| |Titulo y descripción invalidos|Faker|Negativo|
|110| |Campos muy largos (15000 caracteres)|Faker|Negativo|
|111| |Campos solo con caracteres especiales|Faker|Negativo|
|112| |Campos vacíos|Faker|Negativo|
|113|Como usuario administrador edito el idioma del sitio web|Idioma valido|Faker|Positivo|
|114| |Idioma invalido|Faker|Negativo|
|115| |Campo vacío|Faker|Negativo|
|116| |Campos muy largo (15000 caracteres)|Faker|Negativo|
|117| |Campos solo con caracteres especiales|Faker|Negativo|
|118|Como usuario administrador edito la meta data del sitio web|Meta titulo y descripción validos|Faker|Positivo|
|119| |Con titulo pero sin descripción|Faker|Negativo|
|120| |Con descripción pero sin titulo|Faker|Negativo|
|121| |Titulo y descripción invalidos|Faker|Negativo|
|122| |Campos muy largos (15000 caracteres)|Faker|Negativo|
|123| |Campos solo con caracteres especiales|Faker|Negativo|
|124| |Campos vacíos|Faker|Negativo|
