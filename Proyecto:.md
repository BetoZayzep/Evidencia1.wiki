### Proyecto

El proyecto está desarrollado utilizando las siguientes tecnologías:

- **Front-end:** HTML, JavaScript
- **Back-end:** Java con Servlets
- **Base de datos:** No se utiliza una base de datos en este proyecto; los datos se almacenan temporalmente en la sesión del usuario.

#### Estructura de archivos

1. `index.html`: Es la página inicial con el formulario de registro de usuarios.
2. `script.js`: Contiene una función para calcular el IMC de un usuario.
3. `Registro.jsp`: Página JSP que muestra el formulario de registro y envía los datos al servlet.
4. `RegistroServlet.java`: Servlet Java que procesa los datos del formulario y almacena información en la sesión del usuario.
5. `IMCData.java`: Clase Java que define la estructura para almacenar datos del cálculo de IMC en el historial.
6. `calculadora.html`: Página JSP que muestra el IMC actual y el historial de cálculos de IMC del usuario.

