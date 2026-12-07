# StelaFin: Politica de privacidad

Ultima actualizacion: 7 de diciembre de 2026.

StelaFin es una herramienta personal y privada que se ejecuta unicamente en el computador de su propietaria. No es un servicio publico y no tiene otros usuarios.

## Que datos usa

StelaFin accede, con autorizacion explicita mediante Google OAuth (permiso gmail.modify), a una unica cuenta de Gmail dedicada a recibir extractos bancarios de su propietaria. Lee esos correos y sus adjuntos y les agrega etiquetas para marcar cuales ya fueron procesados. No envia ni elimina correos.

## Como se usan y donde se guardan

Los adjuntos se procesan en memoria en el computador local. Los movimientos extraidos se guardan en una hoja de calculo privada de Google Sheets de la misma propietaria. Para categorizar comercios se envian a la API de Anthropic solo nombres de comercio o texto enmascarado, nunca numeros de cuenta, documentos de identidad, montos ni credenciales.

## Con quien se comparten

Los datos no se venden, no se comparten con terceros y no se usan para publicidad. El uso de la informacion recibida de las APIs de Google cumple la Politica de Datos de Usuario de los Servicios de API de Google, incluidos los requisitos de Uso Limitado.

## Retencion y eliminacion

La propietaria puede revocar el acceso en cualquier momento desde https://myaccount.google.com/permissions y borrar la hoja de calculo y los archivos locales.

## Contacto

Para preguntas sobre esta politica, abre un issue en este repositorio.
