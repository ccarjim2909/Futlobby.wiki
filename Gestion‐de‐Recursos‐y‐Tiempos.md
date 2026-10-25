# Gestión de Recursos y Tiempos

Este documento detalla la infraestructura, herramientas de software, asignación de perfiles técnicos y la metodología utilizada para estimar y controlar el tiempo de desarrollo en **Futlobby**[cite: 1].

---

## Herramientas y Recursos Materiales Utilizados

| Categoría | Herramienta / Servicio | Propósito en el Proyecto |
| --- | --- | --- |
| **Entorno de Desarrollo** | VS Code / IntelliJ IDEA | Editor principal de código |
| **Ejecución y Lenguaje** | Node.js v24 LTS | Entorno de ejecución en servidor |
| **Diseño y Prototipado** | Figma / FigJam | Diseño UI/UX y diagrama de flujos |
| **Pruebas de API** | Postman v12 | Testeo manual e inspección de HTTP endpoints |
| **Frameworks de Test** | Vitest & Supertest | Pruebas unitarias e integración en el Backend |
| **Base de Datos** | MongoDB Atlas | Cluster NoSQL hospedado en la nube (Plan Free) |
| **Despliegue** | Vercel (Client) + Render (Server) | Alojamiento en producción con HTTPS |
| **Gestión de Tiempos** | Toggl Track | Medición y control de horas reales por issue |

---

## Método de Estimación de Esfuerzo (Planning Poker)

Para estimar el tiempo de las tareas antes de cada Sprint, el equipo utiliza la técnica de **Planning Poker** basada en la secuencia de Fibonacci adaptada a horas estimadas ($1, 2, 3, 5, 8$ horas)[cite: 1]:

1. El Product Owner presenta el Issue al equipo.
2. Cada desarrollador propone una estimación en horas.
3. Si hay discrepancias notables (ej. uno propone 2h y otro 8h), se debaten las complejidades ocultas.
4. Se alcanza un consenso y el Scrum Master registra el valor en el campo personalizado **"Estimación (horas)"** de GitHub Projects.

---

## Control de Tiempos y Velocidad del Equipo
- **Seguimiento diario:** Todo el trabajo técnico debe registrarse mediante la extensión o web app de **Toggl Track**[cite: 1].
- **Cálculo de Velocidad:** Al finalizar cada Sprint, se suma el total de horas estimadas completadas frente a las horas reales trabajadas. Esto ayuda a ajustar la capacidad real para el siguiente Sprint[cite: 1].
- **Informe Final:** Al concluir la Fase 3, se exportará el informe consolidado en PDF desde Toggl Track e integrará en `/docs/informe-horas.pdf`[cite: 1].