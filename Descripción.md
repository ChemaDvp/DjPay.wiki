El proyecto está estructurado en dos partes principales:
- **1. Backend:** La sección del backend está desarrollada utilizando Java y el framework Spring Boot.
- **2. Frontend:** La aplicación móvil esta construida en Android Studio.

## 1. Backend en Java y Spring Boot

La elección de Java y Spring Boot para el desarrollo del backend responde a la necesidad de crear una solución robusta, escalable y segura. Spring Boot facilita la creación de aplicaciones independientes, que son fáciles de ejecutar y que permiten una rápida implementación de servicios web. En este proyecto, el backend se encarga de gestionar las solicitudes de los usuarios, almacenarlas en una base de datos y proporcionar una interfaz administrativa para el DJ. Las principales funcionalidades del backend incluyen:

- **Gestión de Usuarios:** Registro y autenticación de usuarios, garantizando que solo los asistentes registrados puedan hacer peticiones.
- **Gestión de Peticiones:** Recepción, almacenamiento y priorización de las peticiones musicales enviadas por los usuarios.
- **Interfaz para el DJ:** Un panel de control donde el DJ puede ver las solicitudes en tiempo real, organizarlas y seleccionar las canciones a reproducir.
- **Notificaciones en Tiempo Real:** Uso de WebSockets para proporcionar actualizaciones instantáneas tanto al DJ como a los usuarios sobre el estado de sus solicitudes.

## 2. Aplicación Móvil en Android Studio

La parte móvil del proyecto está desarrollada en Android Studio, la plataforma oficial para el desarrollo de aplicaciones Android. Esta elección permite aprovechar una amplia gama de herramientas y bibliotecas nativas, optimizando el rendimiento y la experiencia del usuario. Las funcionalidades clave de la aplicación móvil incluyen:

- **Interfaz de Usuario Intuitiva:** Un diseño atractivo y fácil de usar que permite a los usuarios navegar por la aplicación sin complicaciones.
- **Envío de Peticiones:** Los usuarios pueden buscar canciones y enviarlas como peticiones al DJ en tiempo real.
- **Estado de la Solicitud:** Los usuarios reciben notificaciones sobre el estado de sus peticiones, incluyendo si han sido aceptadas o rechazadas.
- **Integración Social:** Posibilidad de compartir peticiones y la experiencia en redes sociales, incentivando la participación y promoción del evento.

## Objetivos del Proyecto

El principal objetivo de este proyecto es mejorar la experiencia en discotecas mediante la integración tecnológica, permitiendo una mayor interacción entre el público y el DJ. Además, se busca:

- **Fomentar la Participación:** Involucrar a los asistentes en la creación de la atmósfera musical, haciendo que se sientan parte integral del evento.
- **Optimizar la Gestión del DJ:** Proporcionar al DJ una herramienta eficiente para gestionar y priorizar las solicitudes de música.
- **Proveer una Plataforma Escalable:** Asegurar que la aplicación pueda manejar un gran número de usuarios y solicitudes sin comprometer el rendimiento.




