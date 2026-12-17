# Auditoria UX 
Lista de peliculas por ver. 
Pagina publicada: https://jhosephyapo.github.io/lab08-dom/tarea/

## Cambios aplicados 

| Heurística | Problema en la pantalla original | Solución aplicada en el rediseño |
|---|---|---|
| **1. Visibilidad del estado del sistema** | Al agregar, modificar o eliminar una película, no se mostraba ningún mensaje que confirmara la acción. | Se incorporaron mensajes visibles como «Película agregada correctamente» y «Película modificada correctamente». |
| **2. Relación entre el sistema y el mundo real** | La interfaz era demasiado básica y no diferenciaba visualmente las secciones ni las acciones. | Se organizaron los elementos en tarjetas con títulos descriptivos, etiquetas y botones con nombres claros. |
| **3. Control y libertad del usuario** | Al eliminar una película, esta desaparecía definitivamente y no existía una opción para recuperarla. | Se implementó un botón «Deshacer» que permite restaurar una película eliminada durante 10 segundos. También se agregó la opción de cancelar una edición. |
| **4. Consistencia y estándares** | Los elementos no tenían una identidad visual definida y carecían de una organización uniforme. | Se establecieron variables CSS para los colores, botones con estilos consistentes, bordes redondeados y espaciados uniformes. |
| **5. Prevención de errores** | La pantalla original no ofrecía retroalimentación específica cuando los campos estaban vacíos después de aplicar `trim()`. | Se incorporó una validación de los campos para evitar registrar películas sin título o director. También se utilizaron campos obligatorios (`required`). |
