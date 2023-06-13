Guía de Configuración y Ejecución del Proyecto
Esta guía proporciona los pasos necesarios para configurar, ejecutar el programa y crear un JAR ejecutable a partir del código almacenado en el repositorio.

Requisitos previos
Asegúrate de tener instalado lo siguiente en tu entorno de desarrollo:

Java Development Kit (JDK)
Git (opcional, si deseas clonar el repositorio)
Pasos
Sigue los siguientes pasos para configurar, ejecutar el programa y crear un JAR ejecutable:

Clonar el repositorio (opcional):

Si aún no tienes el código en tu máquina local, puedes clonar el repositorio utilizando el siguiente comando:
bash

git clone https://github.com/BetoZayzep/Evidencia1

Importar el proyecto en tu entorno de desarrollo:

Abre tu IDE (Eclipse, IntelliJ, etc.).
Importa el proyecto desde el directorio donde has clonado el repositorio o donde tienes almacenado el código.
Importar dependencias (si es necesario):

El código puede hacer uso de bibliotecas externas. Si hay dependencias mencionadas en el proyecto, asegúrate de que estén configuradas correctamente. Puedes utilizar una herramienta de gestión de dependencias como Maven o Gradle para importarlas.
Compilar el programa:

En tu entorno de desarrollo, compila el programa haciendo clic derecho en el archivo MainApp.java y seleccionando la opción "Compile" (Compilar) o utilizando el comando correspondiente en la línea de comandos:

javac MainApp.java
Ejecutar el programa:

Ejecuta el programa haciendo clic derecho en el archivo MainApp.java y seleccionando la opción "Run" (Ejecutar) o utilizando el comando correspondiente en la línea de comandos:

java MainApp
Sigue las instrucciones que se muestran en la consola para interactuar con la aplicación.
Crear el JAR ejecutable:

Para crear un JAR ejecutable que contenga el programa, ejecuta el siguiente comando desde la línea de comandos, en el directorio raíz del proyecto:
arduino

jar cfe app.jar MainApp *.class
Ahora tendrás un archivo JAR llamado app.jar que contiene el programa y todas las clases necesarias.
Ejecutar el JAR:

Puedes ejecutar el JAR ejecutable con el siguiente comando:

java -jar app.jar
Esto iniciará la aplicación y podrás interactuar con ella de la misma manera que al ejecutar el programa desde el código fuente.
Asegúrate de tener todas las dependencias necesarias y de que el código se compile y ejecute correctamente antes de crear el JAR ejecutable.

