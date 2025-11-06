Para cada historia incluyo: título, como [rol] quiero [acción] para [beneficio] y criterios de aceptación.

HU01 — Registro de cuenta

Como usuario quiero registrarme con nombre, correo y contraseña para poder usar la app.

Criterios: campos obligatorios, contraseñas coincidentes, correo único, confirmación visual.

HU02 — Iniciar sesión

Como usuario quiero iniciar sesión con correo y contraseña para acceder a mis funciones.

Criterios: inicio exitoso con credenciales correctas; mensaje de error si no.

HU03 — Ver lista de eventos

Como usuario quiero ver la lista de eventos para explorar opciones disponibles.

Criterios: lista cargada, muestra título, fecha y lugar; tocar abre detalle.

HU04 — Ver detalle del evento

Como usuario quiero ver toda la información de un evento para decidir si me interesa.

Criterios: muestra título, fecha, lugar, descripción y botón de inscripción.

HU05 — Crear evento

Como usuario autenticado quiero crear un evento para publicarlo en la lista.

Criterios: campos validados, guardado en BD, aparece en lista pública.

HU06 — Editar evento

Como creador del evento quiero editar los datos del evento para corregir o actualizar información.

Criterios: cambios persistentes, sólo disponible para el creador.

HU07 — Eliminar evento

Como creador del evento quiero eliminarlo para removerlo de la lista.

Criterios: confirmación de borrado, evento desaparece de la lista.

HU08 — Inscribirse / marcar interés

Como usuario quiero inscribirme o marcar interés para guardar el evento en Mis Eventos.

Criterios: acción disponible en detalle; refleja en “Mis eventos”.

HU09 — Ver Mis Eventos

Como usuario quiero ver sólo los eventos donde participé o creé para controlar mis actividades.

Criterios: lista filtrada por usuario, permite ver detalle.

HU10 — Editar perfil

Como usuario quiero editar mi nombre y correo para mantener mis datos actualizados.

Criterios: cambios guardados y reflejados en la sesión.

HU11 — Cerrar sesión

Como usuario quiero cerrar sesión para proteger mi cuenta en el dispositivo compartido.

Criterios: vuelve a pantalla de login y no permite acceso a funciones sin autenticar.

HU12 — Buscar eventos

Como usuario quiero buscar eventos por título o lugar para encontrar rápidamente lo que necesito.

Criterios: campo de búsqueda responde y filtra la lista.

HU13 — Validaciones de formulario

Como usuario quiero recibir mensajes si falta información para corregir antes de guardar.

Criterios: validaciones en crear/editar evento y registro.

HU14 — Notificación visual (éxito/fracaso)

Como usuario quiero ver toasts o mensajes de éxito/fracaso para saber si la acción fue realizada.

Criterios: mensajes al guardar, eliminar, login fallido, etc.

HU15 — Generar APK para pruebas

Como equipo queremos generar un APK release/debug para entregar al profesor e instalar en dispositivos.

Criterios: APK instalable y funcional, con README del proceso.