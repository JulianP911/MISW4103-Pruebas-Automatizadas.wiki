## Escenarios de pruebas

### Escenario de prueba (E001)

**Nombre:** Como usuario administrador realizo el inicio sesión en Ghost **(caso positivo)**

**Pasos de ejecución:**

* Se ingresa a la página correspondiente a login -> **Given**
* Se ingresa un correo valido -> **When**
* Se ingresa una contraseña valida -> **And**
* Se da clic en el botón de iniciar de sesión -> **And**
* Se verifica que se encuentre en el dashboard -> **Then**

**Funcionalidad asociada:** F001

**Definición del escenario en Kraken:** 1_loginSuccess.feature

**Definición del escenario en Puppeteer:** Este escenario esta documentado en el archivo fuente corresponde a una función definida.

### Escenario de prueba (E002)

**Nombre:** Como usuario administrador realizo el inicio sesión en Ghost **(caso negativo)**

**Pasos de ejecución:**

* Se ingresa a la página correspondiente a login -> **Given**
* Se ingresa un correo vacío - correo invalido -> **When**
* Se ingresa una contraseña vacía - contraseña invalida -> **And**
* Se da clic en el botón de iniciar de sesión -> **And**
* Se valida el mensaje de error -> **Then**

**Funcionalidad asociada:** F001

**Definición del escenario en Kraken:** 2_loginFailure.feature

**Definición del escenario en Puppeteer:** Este escenario esta documentado en el archivo fuente corresponde a una función definida.

### Escenario de prueba (E003)

**Nombre:** Como usuario administrador restablezco la contraseña de mi usuario **(caso negativo)**

**Pasos de ejecución:**

* Se ingresa a la página correspondiente a login -> **Given** 
* Se ingresa un correo no existente en base de datos -> **When** 
* Se da clic en el botón de olvide contraseña -> **And** 
* Se valida el mensaje de error -> **Then**

**Funcionalidad asociada:** F002

**Definición del escenario en Kraken:** 3_loginForgotFailure.feature

**Definición del escenario en Puppeteer:** Este escenario esta documentado en el archivo fuente corresponde a una función definida.

### Escenario de prueba (E004)

**Nombre:** Como usuario administrador creo un nuevo post para publicarlo en el sitio web **(caso positivo)**

**Pasos de ejecución:**

* Se realiza el inicio de sesión con información valida -> Given 
* Se da clic en el botón de Posts -> When 
* Se da clic en el botón de New Post -> And 
* Se ingresa una cadena de texto al título del post -> And 
* Se ingresa un texto al contenido del post -> And 
* Se da clic en el publish-> And 
* Se da clic en Continue, final review -> And 
* Se da clic en Publish post, right now -> And 
* Se da clic en published -> And 
* Se valida que el post este creado en la lista de post publicados -> Then 

**Funcionalidad asociada:** F003

**Definición del escenario en Kraken:** 12_postPublished.feature

**Definición del escenario en Puppeteer:** Este escenario esta documentado en el archivo fuente corresponde a una función definida.

### Escenario de prueba (E005)

**Nombre:** Como usuario administrador creo un nuevo borrador de post para el sitio web **(caso positivo)**

**Pasos de ejecución:**

* Se realiza el inicio de sesión con información valida -> **Given** 
* Se da clic en el botón de Posts -> **when** 
* Se da clic en el botón de New Post -> **And** 
* Se ingresa una cadena de texto al título del post -> **And** 
* Se ingresa un texto al contenido del post -> **And** 
* Se da click en el botón de Posts-> **And** 
* Se valida que aparezca el borrador del post en el listado de posts categoría Drafts -> **Then**

**Funcionalidad asociada:** F003

**Definición del escenario en Kraken:** 11_postDraft.feature

**Definición del escenario en Puppeteer:** Este escenario esta documentado en el archivo fuente corresponde a una función definida.

### Escenario de prueba (E006)

**Nombre:** Como usuario administrador creo un nuevo post con publicación programada **(caso positivo)**

**Pasos de ejecución:**

* Se realiza el inicio de sesión con información valida -> **Given**
* Se da clic en el botón de Posts -> **When** 
* Se da clic en el botón de New Post -> **And** 
* Se ingresa una cadena de texto al título del post -> **And** 
* Se ingresa un texto al contenido del post -> **And** 
* Se selecciona el botón de publicar -> **And** 
* Se da clic en el dropdown de Schedule for later -> **And** 
* Se ingresa en el campo de fecha de publicación una hora futura -> **And** 
* Se de clic en el botón Continue, final review -> **And** 
* Se da clic en el botón Publish post -> **And** 
* Se da clic en el botón de Posts -> **And** 
* Se valida que aparezca el post programado en el listado de posts categoría Schedule -> **Then**

**Funcionalidad asociada:** F003

**Definición del escenario en Kraken:** 13_postScheduled.feature

**Definición del escenario en Puppeteer:** Este escenario esta documentado en el archivo fuente corresponde a una función definida.

### Escenario de prueba (E007)

**Nombre:** Como usuario administrador creo un nuevo tag **(caso positivo)**

**Pasos de ejecución:**

* Se realiza el inicio de sesión con información valida -> **Given** 
* Se da clic en el botón de Tags -> **When** 
* Se da clic en el botón de New Tag -> **And** 
* Se ingresa una cadena de texto al nombre del Tag -> **And** 
* Se ingresa un texto a la descripción del Tag -> **And** 
* Se ingresa una cadena de texto correspondiente al color en hexadecimal -> **And** 
* Se da click el botón Save -> **And** 
* Se da click en el botón de Tags -> **And** 
* Se da click en el botón de Published tags -> **And** 
* Se valida que el tag este creado en la lista de tags -> **Then** 

**Funcionalidad asociada:** F004

**Definición del escenario en Kraken:** 17_tagSuccess.feature

**Definición del escenario en Puppeteer:** Este escenario esta documentado en el archivo fuente corresponde a una función definida.

### Escenario de prueba (E008)

**Nombre:** Como usuario administrador creo un nuevo tag **(caso negativo)**

**Pasos de ejecución:**

* Se realiza el inicio de sesión con información valida -> **Given** 
* Se da clic en el botón de Tags -> **When** 
* Se da clic en el botón de New Tag -> **And** 
* Se ingresa una cadena de texto a la descripción del Tag -> **And** 
* Se ingresa una cadena de texto correspondiente al color en hexadecimal -> **And** 
* Se da clic el botón Save -> **And** 
* Se valida el mensaje de error exigiendo un nombre para el tag -> **Then**  

**Funcionalidad asociada:** F004

**Definición del escenario en Kraken:** 18_tagFailure.feature

**Definición del escenario en Puppeteer:** Este escenario esta documentado en el archivo fuente corresponde a una función definida.

### Escenario de prueba (E009)

**Nombre:** Como usuario administrador creo un nuevo internal tag con categoría interna **(caso positivo)**

**Pasos de ejecución:**

* Se realiza el inicio de sesión con información valida -> **Given** 
* Se da clic en el botón de Tags -> **When** 
* Se da clic en el botón de create a New tag -> **And** 
* Se ingresa una cadena de texto al nombre del Tag inicializando con # -> **And** 
* Se ingresa una cadena de texto a la descripción del Tag -> **And** 
* Se ingresa una cadena de texto correspondiente al color en hexadecimal -> **And** 
* Se da clic el botón save -> **And** 
* Se da clic en el botón de Tags -> **And** 
* Se da clic en el botón de Internal tags -> **And** 
* Se valida que el tag este creado en la lista de internal tags -> **Then**   

**Funcionalidad asociada:** F004

**Definición del escenario en Kraken:** 17_tagSuccess.feature

**Definición del escenario en Puppeteer:** Este escenario esta documentado en el archivo fuente corresponde a una función definida.

### Escenario de prueba (E010)

**Nombre:** Como usuario administrador creo un nuevo member para suscribirlo al contenido del sitio web **(caso positivo)**

**Pasos de ejecución:**

* Se realiza el inicio de sesión con información valida -> **Given** 
* Se da clic en el botón de Members -> **When** 
* Se da clic en el botón de New Member -> **And** 
* Se ingresa una cadena de texto al campo nombre del member -> **And** 
* Se ingresa una cadena de texto al campo email que sea valido -> **And** 
* Se ingresa un texto en el campo nota del member -> **And** 
* Se da clic el botón Save -> **And** 
* Se da clic en el botón de Members -> **And** 
* Se valida que el member este creado en la lista de members -> **Then** 

**Funcionalidad asociada:** F005

**Definición del escenario en Kraken:** 6_memberSuccess.feature

**Definición del escenario en Puppeteer:** Este escenario esta documentado en el archivo fuente corresponde a una función definida.

### Escenario de prueba (E011)

**Nombre:** Como usuario administrador creo un nuevo member para suscribirlo al contenido del sitio web **(caso negativo)**

**Pasos de ejecución:**

* Se realiza el inicio de sesión con información valida -> **Given** 
* Se da clic en el botón de Members -> **When** 
* Se da clic en el botón de New Member -> **And** 
* Se ingresa una cadena de texto al campo nombre del member -> **And** 
* Se ingresa una cadena de texto al campo email que sea invalido -> **And** 
* Se ingresa un texto en el campo nota del member -> **And**  
* Se da clic el botón Save -> **And** 
* Se valida el mensaje de error exigiendo un correo para el member -> **Then** 

**Funcionalidad asociada:** F005

**Definición del escenario en Kraken:** 5_memberFailure.feature

**Definición del escenario en Puppeteer:** Este escenario esta documentado en el archivo fuente corresponde a una función definida.

### Escenario de prueba (E012)

**Nombre:** Como usuario administrador creo una nueva page para publicarla en el sitio web **(caso positivo)**

**Pasos de ejecución:**

* Se realiza el inicio de sesión con información valida -> **Given**
* Se da clic en el botón de Pages -> **When**
* Se da clic en el botón de New Page -> **And**
* Se ingresa una cadena de texto al título de la page -> **And**
* Se ingresa un texto al contenido de la page -> **And**
* Se da click en el Publish-> **And**
* Se da click en Continue, final review -> **And**
* Se da click en Publish page, right now -> **And**
* Se da click en Pages -> **And**
* Se valida que la page este creada en la lista de pages -> **Then**

**Funcionalidad asociada:** F006

**Definición del escenario en Kraken:** 8_pagePublished.feature

**Definición del escenario en Puppeteer:** Este escenario esta documentado en el archivo fuente corresponde a una función definida.

### Escenario de prueba (E013)

**Nombre:** Como usuario administrador creo un nuevo borrador de page para el sitio web **(caso positivo)**

**Pasos de ejecución:**

* Se realiza el inicio de sesión con información valida -> **Given** 
* Se da clic en el botón de Pages -> **When** 
* Se da clic en el botón de New Page -> **And** 
* Se ingresa una cadena de texto al título del page -> **And** 
* Se ingresa un texto al contenido del page -> And 
* Se da clic en el botón para regresar a la sección pages -> And 
* Se valida que la page este en la lista de pages como drafted -> Then 

**Funcionalidad asociada:** F006

**Definición del escenario en Kraken:** 7_pageDraft.feature

**Definición del escenario en Puppeteer:** Este escenario esta documentado en el archivo fuente corresponde a una función definida.

### Escenario de prueba (E014)

**Nombre:** Como usuario administrador creo una nueva page con publicación programada **(caso positivo)**

**Pasos de ejecución:**

* Se realiza el inicio de sesión con información valida -> **Given** 
* Se da clic en el botón de Pages -> **When** 
* Se da clic en el botón de New Page -> **And** 
* Se ingresa una cadena de texto al título del page -> **And** 
* Se ingresa un texto al contenido del page -> **And** 
* Se da click en el botón de Publish -> **And** 
* Se da clic en el dropdown de Schedule for later -> **And** 
* Se ingresa en el campo de fecha de publicación una hora futura -> **And** 
* Se de clic en el botón Continue, final review -> **And** 
* Se da clic en el botón Publish page -> **And** 
* Se valida que la page este en la lista de pages como scheduled -> **Then**

**Funcionalidad asociada:** F006

**Definición del escenario en Kraken:** 9_pageScheduled.feature

**Definición del escenario en Puppeteer:** Este escenario esta documentado en el archivo fuente corresponde a una función definida.

### Escenario de prueba (E015)

**Nombre:** Como usuario administrador edito un post creado previamente de mis borradores **(caso positivo)**

**Pasos de ejecución:**

* Se realiza el inicio de sesión con información valida -> **Given** 
* Se realiza la creación de un post -> **And** 
* Se da clic en el botón de Posts -> **When** 
* Se selecciona el post que ha sido creado previamente -> **And** 
* Se ingresa una nueva cadena de texto al título del post -> **And** 
* Se da clic en el botón Posts para regresar al listado -> **And** 
* Se da clic en el botón Drafts -> **And** 
* Se valida que el post que ha sido creado previamente se le ha modificado el titulo -> **Then**	 

**Funcionalidad asociada:** F007

**Definición del escenario en Kraken:** 14_postEdited.feature

**Definición del escenario en Puppeteer:** Este escenario esta documentado en el archivo fuente corresponde a una función definida.

### Escenario de prueba (E016)

**Nombre:** Como usuario administrador edito un tag creado previamente **(caso positivo)**

**Pasos de ejecución:**

* Se realiza el inicio de sesión con información valida -> **Given** 
* Se realiza la creación de un tag -> **And** 
* Se da clic en el botón de Tags -> **When** 
* Se selecciona el tag que ha sido creado previamente -> **And** 
* Se ingresa una nueva cadena de texto al campo del nombre del tag -> **And** 
* Se da clic en el botón Save -> **And** 
* Se da clic en el botón Tags para regresar al listado -> **And** 
* Se valida que el tag que ha sido creado previamente se le ha modificado el titulo -> **Then**		 

**Funcionalidad asociada:** F008

**Definición del escenario en Kraken:** 19_tagEdited.feature

**Definición del escenario en Puppeteer:** Este escenario esta documentado en el archivo fuente corresponde a una función definida.

### Escenario de prueba (E017)

**Nombre:** Como usuario administrador edito un member creado previamente **(caso positivo)**

**Pasos de ejecución:**

* Se realiza el inicio de sesión con información valida -> **Given** 
* Se realiza la creación de un member -> **And** 
* Se da clic en el botón de Members-> **When** 
* Se selecciona el member que ha sido creado previamente -> **And** 
* Se ingresa una nueva cadena de texto al campo del correo del member -> **And** 
* Se da clic en el botón Save -> **And** 
* Se da clic en el botón de Members -> **And** 
* Se valida que el member que ha sido creado previamente se le ha modificado el correo -> Then 	 

**Funcionalidad asociada:** F009

**Definición del escenario en Kraken:** 6_memberEdited.feature

**Definición del escenario en Puppeteer:** Este escenario esta documentado en el archivo fuente corresponde a una función definida.

### Escenario de prueba (E018)

**Nombre:** Como usuario administrador edito una page creada previamente de mis borradores **(caso positivo)**

**Pasos de ejecución:**

* Se realiza el inicio de sesión con información valida -> **Given** 
* Se realiza la creación de una page -> **And** 
* Se da clic en el botón de Pages -> **When** 
* Se selecciona la page que ha sido creada previamente -> **And** 
* Se ingresa una nueva cadena de texto al campo del nombre de page -> **And** 
* Se da clic en el botón Pages para regresar al listado -> **And** 
* Se valida que la page que ha sido creada previamente se le ha modificado el titulo -> **Then** 

**Funcionalidad asociada:** F010

**Definición del escenario en Kraken:** 10_pageEdited.feature

**Definición del escenario en Puppeteer:** Este escenario esta documentado en el archivo fuente corresponde a una función definida.

### Escenario de prueba (E019)

**Nombre:** Como usuario administrador asigno un tag a un post que ya se encuentra publicado en el sitio web **(caso positivo)**

**Pasos de ejecución:**

* Se realiza el inicio de sesión con información válida -> **Given** 
* Se realiza la creación y publicación de un post -> **And** 
* Se realiza la creación de un tag -> **And** 
* Se da clic en el botón de Posts -> **when** 
* Se selecciona el post que ha sido creado previamente -> **And** 
* se da clic en el botón de Post settings -> **And** 
* Se selecciona el tag creado previamente por medio del dropdown correspondiente a Tags -> **And** 
* Se da clic en el botón Update -> **And** 
* Se da clic en el botón Posts para regresar al listado -> **And** 
* Se da click en el botón de filtro All tags -> **And** 
* Se selecciona el tag que se le ha asignado al post -> **And** 
* Se verifica que al filtrar aparezca el post al cual se le asigno el tag -> **Then**

**Funcionalidad asociada:** F004

**Definición del escenario en Kraken:** 19_postWithTag.feature

**Definición del escenario en Puppeteer:** Este escenario esta documentado en el archivo fuente corresponde a una función definida.

### Escenario de prueba (E020)

**Nombre:** Como usuario administrador elimino un post **(caso positivo)**

**Pasos de ejecución:**

* Se realiza el inicio de sesión con información valida -> **Given** 
* Se realiza la creación de un post -> **And** 
* Se da clic en el botón de Posts -> **When** 
* Se selecciona el post previamente creado -> **And**
* se da clic en el botón de Post settings -> **And** 
* Se da clic en el botón de Delete post -> **And**
* Se da clic en el botón de Delete de confirmación -> **And** 
* Se valida que el listado de posts el post que ha sido eliminado no se encuentre -> Then 

**Funcionalidad asociada:** F007

**Definición del escenario en Kraken:** 15_postDeleted.feature

**Definición del escenario en Puppeteer:** Este escenario esta documentado en el archivo fuente corresponde a una función definida.

### Escenario de prueba (E021)

**Nombre:** Como usuario administrador elimino una page **(caso positivo)**

**Pasos de ejecución:**

* Se realiza el inicio de sesión con información valida -> **Given** 
* Se realiza la creación de una page -> **And** 
* Se da clic en el botón de Pages -> **When** 
* Se selecciona la page previamente creado -> **And**
* se da clic en el botón de Page settings -> **And** 
* Se da clic en el botón de Delete page -> **And**
* Se da clic en el botón de Delete de confirmación -> **And** 
* Se valida que el listado de pages la page que ha sido eliminado no se encuentre -> Then 

**Funcionalidad asociada:** F010

**Definición del escenario en Kraken:** 20_pageDeleted.feature

**Definición del escenario en Puppeteer:** Este escenario esta documentado en el archivo fuente corresponde a una función definida.

### Escenario de prueba (E022)

**Nombre:** Como usuario administrador elimino un tag **(caso positivo)**

**Pasos de ejecución:**

* Se realiza el inicio de sesión con información valida -> **Given** 
* Se realiza la creación de un tag -> **And** 
* Se da clic en el botón de Tags -> **When** 
* Se selecciona el tag previamente creado -> **And**
* Se da clic en el botón de Delete tag -> **And**
* Se da clic en el botón de Delete de confirmación -> **And** 
* Se valida que el listado de tag el tag que ha sido eliminado no se encuentre -> Then 

**Funcionalidad asociada:** F008

**Definición del escenario en Kraken:** 21_tagDeleted.feature

**Definición del escenario en Puppeteer:** Este escenario esta documentado en el archivo fuente corresponde a una función definida.

### Escenario de prueba (E023)

**Nombre:** Como usuario administrador elimino un member **(caso positivo)**

**Pasos de ejecución:**

* Se realiza el inicio de sesión con información valida -> **Given** 
* Se realiza la creación de un member -> **And** 
* Se da clic en el botón de Members -> **When** 
* Se selecciona el member previamente creado -> **And**
* Se da clic en el botón de settings member-> **And**
* Se da clic en el botón de Delete member-> **And**
* Se da clic en el botón de Delete de confirmación -> **And** 
* Se valida que el listado de members el member que ha sido eliminado no se encuentre -> Then 

**Funcionalidad asociada:** F009

**Definición del escenario en Kraken:** 22_memberDeleted.feature

**Definición del escenario en Puppeteer:** Este escenario esta documentado en el archivo fuente corresponde a una función definida.