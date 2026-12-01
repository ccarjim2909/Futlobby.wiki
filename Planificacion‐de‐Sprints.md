# Planificación de Sprints · Futlobby

El desarrollo de Futlobby se organiza en **9 Sprints** (desde la preparación del entorno y arquitectura base en el Sprint 1 hasta el cierre, pruebas finales y documentación en el Sprint 9). A continuación se detallan los objetivos y entregables esperados de cada iteración según el backlog del proyecto.

---

## Tabla General de Sprints

| Sprint | Objetivo Principal | Entregables Esperados (Issues del Backlog) |
| :---: | --- | --- |
| **Sprint 1** | **Setup y Arquitectura Base del Estudio** | • Configuración del entorno de desarrollo y reglas del estudio (`AGENTS.md`, plantillas, ramas protegidas)<br>• Estructura base de `/client` (React + Vite) y `/server` (Express + MongoDB)<br>• Endpoint `/api/health` y prueba de conexión completa («La cata») |
| **Sprint 2** | **Integración Continua y Autenticación** | • Configurar integración continua con GitHub Actions<br>• Implementar el registro de usuarios (validación, hash seguro, MongoDB)<br>• Implementar el inicio y cierre de sesión (`JWT` en cookies `HttpOnly` y rutas privadas) |
| **Sprint 3** | **Gestión de Partidos como Organizador** | • Crear partidos como organizador (título, fecha, hora, modalidad, precio, plazas)<br>• Asociar un polideportivo a un partido mediante referencia<br>• Consultar los partidos creados por el usuario autenticado |
| **Sprint 4** | **Exploración y Búsqueda Pública de Partidos** | • Mostrar el listado público de partidos disponibles<br>• Consultar el detalle completo de un partido<br>• Filtrar partidos por localidad y zona<br>• Filtrar partidos por fecha y modalidad |
| **Sprint 5** | **Inscripciones y Control de Plazas** | • Inscribirse en un partido como jugador autenticado<br>• Mostrar los participantes inscritos en un partido<br>• Controlar las plazas disponibles evitando sobrepasar la capacidad<br>• Evitar inscripciones duplicadas del mismo usuario |
| **Sprint 6** | **Pasarela de Pagos** | • Integrar el pago en modo de pruebas (entorno sandbox y validación en servidor)<br>• Registrar y consultar el estado de los pagos (pendiente, completado, fallido)<br>• Gestionar pagos rechazados, operaciones fallidas y reintentos |
| **Sprint 7** | **Cancelaciones, Devoluciones y Avisos** | • Cancelar la inscripción de un jugador liberando su plaza<br>• Permitir al organizador cancelar un partido<br>• Gestionar devoluciones por cancelaciones con trazabilidad<br>• Gestionar plazas liberadas y lista de sustitución con plazo de respuesta<br>• Enviar avisos sobre inscripciones y cambios de partidos |
| **Sprint 8** | **Nivel de Juego, Paneles y Responsive** | • Configurar el nivel de juego en el perfil del jugador<br>• Mostrar y filtrar partidos por nivel de juego<br>• Completar el panel de usuario (inscripciones/pagos) y organizador (partidos creados)<br>• Adaptar la interfaz a dispositivos móviles |
| **Sprint 9** | **Testing, Seguridad y Entrega Final** | • Completar pruebas unitarias y de integración (integrado en CI)<br>• Revisar seguridad, permisos, propiedad de recursos y validaciones<br>• Completar documentación (`README`, variables de entorno, limitaciones) y preparar la entrega/defensa |

---

## Entregables por Sprint
Cada entregable se da por completado cuando la Pull Request correspondiente ha sido revisada y aprobada por otro miembro del equipo, el código está integrado en la rama `develop` y las comprobaciones (`lint` y `test`) han sido superadas.