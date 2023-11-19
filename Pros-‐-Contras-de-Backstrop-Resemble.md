## Backstop

### Pros (Ventajas)

- **Comparación de imágenes con superposición:** Backstop permite una comparación visual eficiente al sobreponer imágenes: reference y test, lo que facilita la identificación de diferencias visuales entre las versiones comparadas. Asimismo, permite interactuar con las imágenes de forma que se pueda conocer en detalle cada cambio evidenciado.

- **Generación del reporte:** La herramienta después de cada ejecución genera un reporte completo donde se puede evidenciar aspectos como la comparación de imágenes entre reference y test, el porcentaje de diferencia existente, el tamaño de pantalla sobre el que se realiza la comparación, filtrar por escenarios de prueba, entre otras.

### Contras (Desventajas)

- **Configuración:** Requiere conocimiento previo la configuración de la herramienta debido a que se debe utilizar nomenclatura especial en el nombrado de imágenes tanto de referencia como test para que a la hora de configuración del archivo backstop.json este se ejecute de forma correcta en las carpetas definidas. Asimismo, se requiere conocer de forma clara el ajuste del view port para que las imágenes comparadas se evaluadas al mismo nivel.

- **Curva de aprendizaje lenta:** Toma tiempo y dedicación el poder entender la herramienta a nivel de configuración y ejecución al ser usada por primera vez. Asimismo, la documentación no es del todo completa y omite aspectos importantes.

- **Personalización del reporte:** La personalización del reporte generado puede ser complicado dado que este genera una gran cantidad de archivos JavaScript que tiene varias funcionalidades que a la hora de modificar no es tan fácil y requiere de conocimiento de la estructura utilizada.

- **Tiempo de ejecución:** Se puedo evidenciar que a medida que se evalúan un ayor número de imágenes aumenta proporcionalmente el tiempo de ejecución lo cual puede llegar a ser un aspecto importante a considerar en proyectos medianos o grandes.

## Resemble

### Pros (Ventajas)

- **Comparación de imágenes con superposición:** Resemble permite una comparación visual eficiente al sobreponer imágenes, lo que facilita la identificación de diferencias entre versiones de la interfaz.

- **Transición fluida entre escenarios:** La herramienta facilita cambiar entre distintos escenarios o versiones de la interfaz, lo que agiliza el proceso de pruebas y comparación.

- **Curva de aprendizaje rápida:** La facilidad de uso y la documentación clara permiten aprender rápidamente cómo usarla.

- **Flexibilidad en la configuración de fuentes de datos:** La capacidad de Resemble para adaptarse a diferentes fuentes de datos (ej. ubicaciones) brinda versatilidad a los desarrolladores y testers.

- **Generación fácil de informes en HTML:** Permite obtener fácilmente información relevante, como las diferencias visuales encontradas entre las versiones, proporcionando estadísticas y visuales que pueden ser integradas sin complicaciones en un informe HTML.

### Contras (Desventajas)

- **Reportes no generados por la herramienta:** Aunque Resemble facilita la comparación de imágenes y la detección de diferencias, no genera informes completos por sí mismo. Esto implica la necesidad de desarrollar informes personalizados según los requisitos del proyecto.

- **Sensibilidad y falsos positivos:** Debido a la alta sensibilidad de la herramienta, existen casos donde se pueden detectar falsos positivos, es decir, identificar cambios mínimos como diferencias significativas. Esto puede generar ruido en los informes y requerir una verificación manual adicional.