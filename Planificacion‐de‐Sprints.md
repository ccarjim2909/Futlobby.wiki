# Planificación de Sprints · Futlobby

El desarrollo de Futlobby se organiza en **6 Sprints de 1 semana de duración cada uno**. A continuación se detallan los objetivos, entregables esperados y fechas estimadas de cada iteración[cite: 1].

---

## Tabla General de Sprints

| Sprint | Fechas Estimadas | Objetivo Principal | Entregables Esperados |
| :---: | --- | --- | --- |
| **Sprint 1** | Semanal (W1) | **Setup y Arquitectura Base** | • Estructura `/client` y `/server`<br>• Conexión MongoDB Atlas + Mongoose<br>• ESLint/Prettier y pipeline inicial CI/CD<br>• Modelos base (`Usuario`, `Pista`, `Partido`) |
| **Sprint 2** | Semanal (W2) | **Autenticación y Roles** | • Endpoints Registro / Login (`JWT` en HttpOnly)<br>• Vistas React de Autenticación<br>• Protección de rutas por roles (`Jugador`, `Organizador`) |
| **Sprint 3** | Semanal (W3) | **Core MVP - Creación y Búsqueda de Partidos** | • CRUD Backend de partidos y listado público<br>• Formulario de creación de partido con precio y cuota<br>• Buscador con filtros por ciudad, hora y nivel |
| **Sprint 4** | Semanal (W4) | **Core MVP - Pasarela de Pagos y Notificaciones** | • Integración con Stripe API (retención/pago por plaza)<br>• Confirmaciones y correos transaccionales con Resend<br>• Cancelación de inscripciones (<24h) |
| **Sprint 5** | Semanal (W5) | **Testing, Valoraciones y Optimización** | • Sistema de valoración post-partido entre jugadores<br>• Tests unitarios/integración (Vitest + Supertest)<br>• Testing visual/E2E con Maestro |
| **Sprint 6** | Semanal (W6) | **Despliegue y Documentación Final** | • Despliegue Frontend en Vercel y Backend en Render<br>• Configuración dominio/variables entorno producción<br>• Documentación técnica en `/docs` e Informe Toggl |

---

## Entregables por Sprint
Cada entregable se da por completado cuando la PR correspondiente ha sido aprobada, el código está integrado en la rama `develop` y las pruebas funcionales han sido superadas.