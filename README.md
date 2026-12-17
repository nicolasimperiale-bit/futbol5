# Fútbol 5

App web para grupos de fútbol 5 amateur: temporadas, anotación a cada partido, armado de equipos (a mano o sorteo parejo), chat por equipo, goles, asistencias, votación de MVP, pagos, tablas y premios.

Se usa desde https://nicolasimperiale-bit.github.io/futbol5/ y se puede agregar a la pantalla de inicio del teléfono.

- `index.html`: la app completa.
- `firebase-config.js`: configuración del proyecto de Firebase donde se guardan los datos.
- `firestore.rules`: reglas de seguridad. Si cambian, hay que pegarlas en la consola de Firebase (Firestore Database → Reglas → Publicar).
