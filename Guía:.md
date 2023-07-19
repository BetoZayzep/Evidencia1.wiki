Clona este repositorio en tu entorno de desarrollo local.
Asegúrate de tener Java y un contenedor de servlets (por ejemplo, Apache Tomcat) instalado en tu sistema.
Configura tu entorno de desarrollo para compilar y ejecutar aplicaciones Java.
Coloca el proyecto dentro del directorio de despliegue del contenedor de servlets (por ejemplo, en el directorio webapps de Tomcat).
Asegúrate de que todas las dependencias necesarias (como JSTL) estén correctamente configuradas en tu entorno.
2. Cómo utilizar la aplicación
Accede a la página index.html en tu navegador web.
Completa el formulario de registro con tu información personal: nombre completo, edad, sexo, estatura, nombre de usuario y contraseña.
Envía el formulario haciendo clic en el botón "Registrar".
Si los datos ingresados son válidos, se calculará el IMC y se mostrará tu IMC actual y un historial de cálculos de IMC en la página calculadora.html.
En calculadora.html, podrás ver una tabla con las fechas y valores de IMC de tus cálculos anteriores.
3. Aspectos de seguridad
Contraseñas: Ten en cuenta que este proyecto, tal como está, almacena las contraseñas en texto claro, lo que no es seguro en una aplicación real. Es recomendable utilizar técnicas de almacenamiento seguro de contraseñas, como el uso de hash y salting.

Configuración del servidor: Asegúrate de que tu servidor esté configurado adecuadamente para proteger la aplicación contra vulnerabilidades conocidas y ataques comunes.

4. Personalización
Si deseas modificar o ampliar el proyecto, puedes realizar las siguientes acciones:

Agregar más campos al formulario de registro, como dirección de correo electrónico, número de teléfono, etc.
Implementar una base de datos para almacenar la información de los usuarios y sus cálculos de IMC de manera persistente.
Mejorar la interfaz de usuario para hacerla más atractiva y amigable.
Recuerda realizar pruebas exhaustivas después de cualquier modificación para asegurarte de que la aplicación funcione correctamente.

