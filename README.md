# AppSalón - Sistema de Gestión de Citas y Servicios en Línea (MVC)

AppSalón es una aplicación web Full Stack diseñada para automatizar el proceso de reserva de citas y gestión de servicios para negocios estéticos o de cuidado personal. El proyecto implementa una arquitectura orientada a objetos modular que permite a los clientes agendar citas de manera interactiva mientras ofrece a los administradores un panel de control para supervisar la operación del negocio.

## Características Principales

* Arquitectura MVC (Modelo-Vista-Controlador): Separación estricta de las responsabilidades de desarrollo, lo que facilita el mantenimiento, la escalabilidad del código y la legibilidad del proyecto.
* Consumo Asíncrono de Datos (AJAX): Uso de Fetch API en el frontend para interactuar con los endpoints del backend, permitiendo la selección de servicios, validación de fechas y confirmación de citas en tiempo real sin recargar la página.
* Autenticación y Control de Accesos: Sistema completo de registro de usuarios, validación de cuentas mediante envío de correos electrónicos, inicio de sesión seguro y reestablecimiento de contraseñas.
* Panel de Administración (CRUD): Interfaz restringida para que los administradores visualicen las citas programadas por fecha, verifiquen los datos de los clientes y gestionen el catálogo de servicios (precios, nombres y disponibilidad).
* Seguridad y Persistencia: Implementación de sentencias preparadas en MySQL para mitigar inyecciones SQL, sanitización de datos de entrada y almacenamiento seguro de credenciales con hashing.

## Tecnologías Utilizadas

* Backend: PHP (Programación Orientada a Objetos y patrones de diseño de software).
* Base de Datos: MySQL (Estructura relacional para la persistencia de usuarios, servicios y citas).
* Frontend: JavaScript Moderno (ES6+), HTML5 Semántico y maquetación responsiva con CSS3 (Sass / SCSS).
* Seguridad: Uso de Middlewares para la protección de rutas basadas en el rol del usuario (Cliente / Administrador).

## Instrucciones para Instalación y Uso Local

Para ejecutar y probar este proyecto en su entorno de desarrollo local (como XAMPP, Laragon o similares), siga los pasos a continuación:

1. Clonar el repositorio:
   ```bash
   git clone [https://github.com/Krlozcrown/appsalon-mv-php.git](https://github.com/Krlozcrown/appsalon-mv-php.git)
