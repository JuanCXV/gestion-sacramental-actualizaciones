# Política de privacidad — Gestor Sacramental Parroquial

Versión 1.4 — 27 de noviembre de 2026. Es la Parte 2 de la licencia de uso que se acepta dentro del programa.

## Los datos son de la parroquia

Los registros sacramentales, los datos personales y el historial se guardan únicamente en el equipo de la
parroquia y en los destinos de copia de seguridad que la propia parroquia elija. La base de datos y las copias
se guardan cifradas.

## El desarrollador no accede a los datos

El programa no tiene servidores propios, telemetría ni conexión con el desarrollador, con la diócesis ni con
terceros para enviar datos. El desarrollador no almacena, no ve, no procesa y no comercializa los datos
parroquiales. Las únicas conexiones a Internet son:

1. **Búsqueda de actualizaciones** (como máximo una vez al día, se puede desactivar): descarga un aviso público
   desde GitHub. No envía registros, nombres ni ningún dato de la parroquia.
2. **Google Drive, solo si la parroquia lo activa** (ver abajo).

## Uso de Google Drive

Si un administrador conecta la cuenta de Google de la parroquia desde el programa («Copias de seguridad →
Google Drive»):

- El programa pide solo el permiso **`drive.file`**: ve y modifica únicamente los archivos que él mismo crea
  (la carpeta de copias del programa). No puede ver ni leer el resto del Drive.
- Lo único que sube son las **copias de seguridad, cifradas con la frase de la parroquia antes de salir del
  equipo** (AES-256). Ni Google ni el desarrollador pueden leer su contenido.
- Usa ese acceso solo para subir, listar, descargar (para restaurar) y borrar las copias automáticas antiguas
  del propio programa.
- La autorización se guarda en el equipo de la parroquia, protegida por Windows. La conexión es directa entre
  el programa y Google: **el desarrollador no recibe tokens, archivos ni datos de la cuenta**.
- No se comparten datos de Google con terceros ni se usan para publicidad, para entrenar modelos de
  inteligencia artificial ni para ningún fin distinto de guardar las copias de la parroquia.
- La conexión se quita en cualquier momento con «Desconectar» en el programa o desde
  <https://myaccount.google.com/permissions>. Las copias ya subidas quedan en el Drive de la parroquia, que
  puede borrarlas cuando quiera.

El uso que hace el programa de la información recibida de las APIs de Google cumple la
[Política de Datos del Usuario de los Servicios de las APIs de Google](https://developers.google.com/terms/api-services-user-data-policy),
incluidos los requisitos de Uso Limitado.

## Tratamiento de datos personales

La parroquia es la Responsable del Tratamiento de los datos personales que registra (Ley 1581 de 2012 de
Colombia). El desarrollador no actúa como Encargado del Tratamiento, porque no recibe ni accede a esos datos.

## Historial

El programa guarda un historial local, que no se puede modificar, de quién inició sesión, consultó, modificó,
expidió o reimprimió registros y cuándo. No guarda contraseñas. Ese historial es de la parroquia.

## Contacto

Para preguntas sobre esta política, escriba al proveedor que le entregó la licencia, o abra un *issue* en este
repositorio (sin incluir datos personales).
