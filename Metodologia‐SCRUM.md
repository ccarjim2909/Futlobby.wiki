# Metodología SCRUM en Futlobby

En **Futlobby** adoptamos el marco ágil **SCRUM** adaptado a un proyecto iterativo de 6 semanas (6 Sprints de 1 semana cada uno) para garantizar entregas incrementales de valor y una respuesta rápida ante imprevistos.

---

## Principios y Artefactos Aplicados

1. **Product Backlog:**  
   Gestionado en [GitHub Projects](https://github.com/users/ccarjim2909/projects/7). Contiene el conjunto de historias de usuario, requerimientos funcionales (`Must`, `Should`, `Could`) y tareas técnicas priorizadas por el Product Owner del Sprint.
2. **Sprint Backlog:**  
   Conjunto de Issues/tareas seleccionadas durante la reunión de *Sprint Planning* para ser completadas dentro de la iteración actual.
3. **Flujo de Trabajo (Kanban Board):**
   Las tareas avanzan secuencialmente a través de las siguientes columnas en nuestro tablero:
   - `To Do`: Tareas del sprint actual listas para ser iniciadas.
   - `In Progress`: Tareas en desarrollo activo.
   - `Done`: Tareas completadas, probadas y aprobadas.

---

## Flujo de Trabajo Individual por Tarea

Para asegurar la trazabilidad técnica y económica del tiempo de desarrollo, cada integrante sigue este protocolo obligatoriamente:

1. Asignarse la tarea de mayor prioridad en `To Do` en **GitHub Projects**.
2. Mover el issue a la columna `In Progress`.
3. Iniciar el temporizador en **Toggl Track** etiquetando la entrada con el título/número del issue correspondiente.
4. Desarrollar la funcionalidad en una rama individual (`feature/*`).
5. Realizar comentarios en el issue de GitHub detallando el avance diario.
6. Al finalizar, pausar/detener el timer en Toggl Track y abrir una **Pull Request** apuntando a `develop`.
7. Tras la aprobación/review por parte de un compañero, hacer merge a `develop` y mover la tarea a `Done`.

---

## Criterios de Priorización
Las tareas en nuestro tablero se clasifican en el campo personalizado **Prioridad** con una jerarquía estricta numerada del **1 al N** (donde 1 es la prioridad máxima). Un mismo desarrollador no puede tener dos tareas con la misma prioridad dentro del mismo Sprint.