# Semana en Casa

App de calendario y organización familiar para José, Alicia y Gael.

Vista de calendario semanal/mensual, lista de la compra compartida, ideas de decoración con enlaces, y resumen semanal — todo sincronizado en tiempo real entre los dispositivos de la familia.

## Arquitectura

- **Frontend**: una única página estática (`index.html`), sin build ni dependencias de servidor. Todo el HTML/CSS/JS vive en ese archivo.
- **Hosting**: [GitHub Pages](https://pages.github.com/), desplegado automáticamente desde la rama `main` cada vez que se hace `git push`.
- **Base de datos**: [Firebase Firestore](https://firebase.google.com/docs/firestore), usado desde el navegador con el SDK modular (`firebase-app.js` / `firebase-firestore.js` v12, cargados directamente desde `gstatic.com`, sin `npm install`).

Todo el estado de la app (semanas, notas, lista de la compra, decoración) vive en un único documento de Firestore: `semanaEnCasa/estado`. La app escucha ese documento en tiempo real (`onSnapshot`), así que un cambio hecho desde el móvil de José aparece al instante en la tablet de Alicia, sin recargar la página.

### Acceso

No hay login. Cualquiera que tenga el enlace a la app puede ver y editar los datos — el mismo modelo que tenía la versión anterior (el artefacto de Claude compartido por enlace). Las reglas de seguridad de Firestore (`firestore.rules`) restringen el acceso exactamente a ese documento; todo lo demás está bloqueado.

### Primer arranque / migración de datos

`index.html` incluye, embebidos, los datos reales de la app en el momento de la migración (semanas, compra, decoración...). La primera vez que la página se carga contra una base de datos Firestore vacía, la propia app detecta que no existe el documento `semanaEnCasa/estado` y lo crea automáticamente con esos datos — no hace falta ningún script de migración aparte ni credenciales de administrador.

## Desarrollo

Este proyecto no tiene build. Para probar cambios localmente basta con abrir `index.html` en un navegador (aunque sin un `firebaseConfig` real no habrá persistencia).

Los cambios se despliegan automáticamente: cualquier `git push` a `main` publica la nueva versión en GitHub Pages en uno o dos minutos.
