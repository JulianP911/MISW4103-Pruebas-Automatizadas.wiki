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

### Escenario de prueba (E002)

**Nombre:** Como usuario administrador realizo el inicio sesión en Ghost **(caso negativo)**

**Pasos de ejecución:**

* Se ingresa a la página correspondiente a login -> **Given**
* Se ingresa un correo vacío - correo invalido -> **When**
* Se ingresa una contraseña vacía - contraseña invalida -> **And**
* Se da clic en el botón de iniciar de sesión -> **And**
* Se valida el mensaje de error -> **Then**

**Funcionalidad asociada:** F001

### Escenario de prueba (E003)

**Nombre:** Como usuario administrador restablezco la contraseña de mi usuario **(caso negativo)**

**Pasos de ejecución:**

* Se ingresa a la página correspondiente a login -> **Given** 
* Se ingresa un correo no existente en base de datos -> **When** 
* Se da clic en el botón de olvide contraseña -> **And** 
* Se valida el mensaje de error -> **Then**

**Funcionalidad asociada:** F002