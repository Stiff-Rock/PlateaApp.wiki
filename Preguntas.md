# Preguntas Técnicas
1. ¿Qué versiones de las herramientas y librerías se requieren?
Para asegurar la compatibilidad y el correcto funcionamiento del proyecto, se requieren las siguientes versiones:

* Java Development Kit (JDK): Versión 21 o superior. Asegúrate de tener la versión correcta configurada en tu entorno de desarrollo.
* Eclipse IDE: Se recomienda utilizar la última versión disponible de Eclipse para aprovechar las últimas mejoras y correcciones de errores.
* Windows Builder: Extensión para Eclipse que facilita el diseño de interfaces gráficas.

2. ¿Cómo puedo agregar nuevas funcionalidades?
Para agregar nuevas funcionalidades a la aplicación, sigue estos pasos:

  2.1. Agregar nuevas vistas:
   * Crea una nueva vista en la carpeta correspondiente.
   * Registra la nueva vista en el controlador principal. Por ejemplo:
   `vistas["tuNumero"] = new _10_Publicar();` En el codigo.

  2.2. Actualizar el modelo:
   * Añade los métodos necesarios en el modelo para manejar los nuevos datos o lógica de negocio.
   * Asegúrate de que el modelo gestione adecuadamente la base de datos, incluyendo la inserción, actualización, eliminación y consulta de datos.

  2.3.Modificar el controlador:
   * El controlador debe actuar como intermediario entre las vistas y el modelo.
   * Actualiza el controlador para manejar las nuevas interacciones del usuario, procesar las acciones necesarias y actualizar las vistas en 
     consecuencia.

3. ¿Dónde se encuentra la documentación del código?
* La documentación del código se genera utilizando Javadoc y está incluida en la última versión del proyecto. Para acceder a la documentación:
* Navega hasta la carpeta docs en el directorio del proyecto.
Abre el archivo index.html en tu navegador web para explorar la documentación detallada de las clases y métodos del proyecto.

***

# Preguntas generales
## ¿Cuál es el objetivo del proyecto?
El objetivo principal del proyecto es crear un aplicación sin animo de lucro en la cual lo usuarios puedo reportar problemas que se encuentran en la su ciudad para esos accidentes puedan ser conocidos o mas fácilmente pudiendo ser arreglado por la mayor facilidad de verlo.

## ¿Quiénes son los principales contribuyentes?
Los principales contribuyentes del proyecto son: [cHion7](https://github.com/cHion7) [AntonL0803](https://github.com/AntonL0803) [Stiff-Rock](https://github.com/Stiff-Rock)

## ¿Qué licencia tiene el proyecto?
Este proyecto está licenciado bajo la MIT License.

## ¿Cómo puedo reportar un problema o solicitar una característica?
Para reportar un problema o solicitar una nueva característica, abre un issue en GitHub aquí (https://github.com/cHion7/Sprint-4/issues).
***
