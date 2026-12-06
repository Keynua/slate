---
title: API Reference

language_tabs: # must be one of https://git.io/vQNgJ
  - shell: cURL
  - ruby: Ruby
  - python: Python
  - javascript: Node.js

toc_footers:
  - <a href='https://www.keynua.com/account-request'>Sign Up for a Developer Key</a>
  - <a href="https://github.com/tripit/slate">Documentation Powered by Slate</a>

includes:
  - custom_fields
  - labels
  - otp
  - errors

search: true

code_clipboard: true
---

# Introducción

> La URL base de nuestra API es distinta por ambiente:

```shell
Pruebas: https://api.stg.keynua.com
Producción: https://api.keynua.com
```

```ruby
Pruebas: https://api.stg.keynua.com
Producción: https://api.keynua.com
```

```python
Pruebas: https://api.stg.keynua.com
Producción: https://api.keynua.com
```

```javascript
Pruebas: https://api.stg.keynua.com
Producción: https://api.keynua.com
```

Bienvenid@ a la documentación del API de Keynua! Puedes usar nuestro API para poder crear contratos, obtener el detalle del mismo o eliminar contratos.

Algunas características de nuestra API:

* Está basada en REST: los payload para los `request` y `response` deben estar en formato `JSON`
* Solo soporta `HTTPS`

En el siguiente gráfico, podrás ver el flujo básico de integración. El proceso es el mismo tanto para los contratos como para la verificación de identidad; lo único que varía es la API que utilizarás y el payload que enviarás según la documentación.

![Image](https://kpublic.s3.amazonaws.com/images/keynua/APIKeynuaDiagram2.jpg)

**El flujo básico consta de:**

1. Crear la transacción usando nuestra API de [Creación de Contrato](#crear-un-contrato) o [Creación de Verificación de Identidad](#crear-verificacion-de-identidad).
2. El usuario recibirá una notificación con un enlace y podrá realizar el proceso de firma del contrato o de identificación desde su dispositivo.
3. Si ocurre un error durante el proceso, el usuario recibirá una notificación para corregirlo.
4. Si la validación es exitosa, se generará el certificado de firma, se finalizará el contrato y se enviará una notificación tanto a los firmantes como al creador del contrato.

Si configuras tu [Webhook](#webhooks), notificaremos a tu API registrada según los [eventos](#tipos-de-eventos-webhook) a los que te hayas inscrito.

Si vas a integrar Keynua en tu sitio web o aplicación móvil, puedes revisar la documentación y los ejemplos de integración:

- [Web](https://github.com/Keynua/public-docs/wiki/Widget)
- [Android](https://github.com/Keynua/android-integration-example)
- [iOS](https://github.com/Keynua/ios-integration-example)

# Autenticación

```shell
curl 'https://api.stg.keynua.com' \
  -H 'x-api-key: YOUR-APIKEY-HERE'
  -H 'authorization: YOUR-API-TOKEN-HERE' \
```

Keynua utiliza **API Keys** y **Authorization tokens** para acceder al API. Una vez ya tengas una cuenta en el ambiente de pruebas de Keynua, puedes acceder a la sección [Developers](https://app.stg.keynua.com/developers) y generar tu APIKey y APIToken. Estos valores deberán ser enviados en la cabecera de la siguiente manera:

Header | Description
--------- | -----------
x-api-key | API Key para acceder al servicio. **Debes usar el valor Secret, NO el ID**
authorization | Token único de autorización. **Debes usar el valor Secret, NO el ID**

<aside class="notice">Si ya estás listo para integrar en producción, por favor contacta al equipo de <code>Keynua</code></aside>

# Entorno de pruebas

En el ambiente de pruebas puedes recorrer un contrato o una verificación de identidad con un resultado ya definido. No envías un flag para activarlo: usas un número de documento del catálogo. La plantilla se arma completa y cada paso que exista responde según ese número.

La URL de pruebas es `https://api.stg.keynua.com`. En producción (`https://api.keynua.com`) el mismo número se procesa como un documento real.

<aside class="notice">
Hay dos formas de probar y no se combinan. <code>templateOptions.mock: true</code> es la forma anterior: al armar la plantilla se omiten los pasos de validación. El entorno de esta sección hace lo contrario: deja esos pasos y simula su resultado. Si envías <code>mock: true</code> junto con un número de esta guía, los pasos que quieres observar no existen.
</aside>

## Cómo funciona


<div></div>

### La forma anterior: `templateOptions.mock`

`mock` es un booleano opcional de `templateOptions`. El valor por defecto es `false`.

Con `mock: true`, al crear el contrato la plantilla queda sin los pasos de validación de identidad. No se crean la invitación ni los recordatorios, RENIEC, ID Perú, el OCR y su aprobación manual, las validaciones de número, vencimiento, nacimiento y contenido, la identidad nacional, DENATRAN, la transcripción del video, la prueba de vida de ese video ni las comparaciones faciales. Sí se crean los pasos de captura y de firma: número de documento, fotos, video, captura 3D, términos, documentos, firma dibujada y PDF. Esos pasos se ejecutan de verdad. No hay un resultado simulado de RENIEC o de comparación facial, porque esos pasos no están en el flujo.

Un grupo masivo (`bulk`), una firma digital o una firma digital local responden `NotSupported`.

En una verificación de identidad, `mock: true` omite el mismo bloque de validación y también FICO, empleo y PLD. Si esa verificación necesita consultar la identidad nacional, la creación falla porque ese paso no se armó. En identidad inteligente la excepción es estrecha: solo se omiten la invitación y los términos. Las validaciones sí se crean.


<div></div>

### La forma actual: un número del catálogo

No agregues `mock`. Crea el flujo con los pasos que quieras probar y usa un número de esta guía.

* Basta con que un firmante tenga un número del catálogo. Si va prellenado al crear, el contrato o la verificación queda marcado por completo. Si el firmante lo escribe durante el flujo, el entorno de prueba aplica a ese firmante.
* El firmante ve este aviso: **Entorno de pruebas: este flujo es simulado en base a los parámetros de prueba enviados**. En ese flujo no se aplican el límite de intentos, la espera entre sesiones ni los bloqueos por IP o reputación de dispositivo. Un bloqueo ya registrado sobre el firmante sigue vigente.
* El rostro y las fotos se guardan tal como se capturaron. El número, los nombres y el resultado de cada validación salen del escenario. Las consultas simuladas (RENIEC, comparación facial, identidad, INE, FICO, PLD y empleo) llegan unos 5 segundos después. Esos pasos se cobran igual que una verificación real.
* El nombre del firmante puede ser cualquiera. Si todavía no hay nombre, se usa `USUARIO PRUEBA SANDBOX`. Los escenarios que comparan nombres usan otro nombre en el documento a propósito.
* Un escenario solo aparece si el flujo incluye ese paso. Un fallo de RENIEC no se ve en una plantilla sin RENIEC.
* En las capturas 3D de estos ejemplos envía `"livenessVariant": "spark"`.
* Perú: un DNI de 8 dígitos que empieza por `99999`. México: una CURP de 18 caracteres que empieza por `SAND900115HDF`. El caso mexicano lo deciden los primeros 16 caracteres. Los dos últimos no cambian el escenario.
* Un número dentro de ese prefijo que no está en el catálogo se rechaza con HTTP `400` y código `UnknownSandboxDocumentNumber`: "El número de documento de prueba no existe. Revisa la tabla de números de prueba."

El OTP de correo o SMS, cuando el flujo lo pide, sigue siendo real. Los errores del formulario de domicilio (`PersonInfoInvalid`, `InvalidFicoInput`) dependen de lo que se escribe ahí y no del número. ID Perú no se puede completar en la app de RENIEC con un DNI `99999`. En el widget, ese paso muestra un botón para continuar con el resultado de prueba, como se indica más abajo.


<div></div>

### Primer request

```shell
curl --request PUT \
  --url https://api.stg.keynua.com/contracts/v1 \
  --header 'x-api-key: YOUR-API-KEY-HERE' \
  --header 'authorization: YOUR-API-TOKEN-HERE' \
  --header 'content-type: application/json' \
  --data '{
  "title": "Prueba de vida aprobada",
  "language": "es",
  "start": true,
  "documents": [{ "name": "Contrato.pdf", "base64": "<PDF_BASE64>" }],
  "users": [{
    "name": "ANA PEREZ LOPEZ",
    "email": "ana.perez@ejemplo.com",
    "groups": ["Firmantes"],
    "prefilledItems": [{ "target": "documentNumber", "value": { "text": "99999000" } }]
  }],
  "templateOptions": {
    "stages": [{
      "groups": [{
        "name": "Firmantes",
        "type": "signers",
        "documentType": "pe-dni",
        "liveness3D": true,
        "documentProvider": "3d",
        "livenessVariant": "spark",
        "documentValidations": ["verify-id-number", "expiration-date"],
        "prefilledActive": true,
        "disableNotification": true,
        "disableTerms": true
      }]
    }]
  }
}'
```

```javascript
const data = JSON.stringify({
  title: "Prueba de vida aprobada",
  language: "es",
  start: true,
  documents: [{ name: "Contrato.pdf", base64: "<PDF_BASE64>" }],
  users: [{
    name: "ANA PEREZ LOPEZ",
    email: "ana.perez@ejemplo.com",
    groups: ["Firmantes"],
    prefilledItems: [{ target: "documentNumber", value: { text: "99999000" } }]
  }],
  templateOptions: {
    stages: [{
      groups: [{
        name: "Firmantes",
        type: "signers",
        documentType: "pe-dni",
        liveness3D: true,
        documentProvider: "3d",
        livenessVariant: "spark",
        documentValidations: ["verify-id-number", "expiration-date"],
        prefilledActive: true,
        disableNotification: true,
        disableTerms: true
      }]
    }]
  }
});
```

Con `99999000` la captura y la validación del número aprueban. Cambia solo el número a `99999101` y la prueba de vida responde `NotPassed`. El resto de esta guía funciona igual: eliges el request del paso que quieres ver y cambias el número de su tabla.

Reemplaza `<PDF_BASE64>` por un PDF. Este A4 de una página en blanco es válido:

```text
JVBERi0xLjQKMSAwIG9iajw8L1R5cGUvQ2F0YWxvZy9QYWdlcyAyIDAgUj4+ZW5kb2JqCjIgMCBvYmo8PC9UeXBlL1BhZ2VzL0NvdW50IDEvS2lkc1szIDAgUl0+PmVuZG9iagozIDAgb2JqPDwvVHlwZS9QYWdlL1BhcmVudCAyIDAgUi9NZWRpYUJveFswIDAgNTk1IDg0Ml0+PmVuZG9iagp4cmVmCjAgNAowMDAwMDAwMDAwIDY1NTM1IGYgCjAwMDAwMDAwMDkgMDAwMDAgbiAKMDAwMDAwMDA1MiAwMDAwMCBuIAowMDAwMDAwMTAxIDAwMDAwIG4gCnRyYWlsZXI8PC9TaXplIDQvUm9vdCAxIDAgUj4+CnN0YXJ0eHJlZgoxNjQKJSVFT0Y=
```

Usar `templateOptions` exige el permiso de plantillas dinámicas. Si el token no lo tiene, la API responde `NotAllowedUsingDynamicTemplates`.

`disableNotification` y `disableTerms` solo acortan la prueba: no se envía la invitación y no aparece el paso de términos. `prefilledActive` deja el número fijo. Si quieres escribirlo en el flujo, quita `prefilledActive` y `prefilledItems`.

## Escenarios para Contratos

`PUT https://api.stg.keynua.com/contracts/v1`

En cada bloque, el JSON de la derecha es el request. La tabla de la izquierda indica qué número poner en `prefilledItems` y qué resultado esperar. El código es el que ves en el ítem de la respuesta y en el webhook.


<div></div>

### Perú: captura 3D, número y vencimiento

Captura el rostro y el DNI, y compara el número y el vencimiento con el valor prellenado. No consulta RENIEC.

```json
{
  "title": "Sandbox PE captura",
  "language": "es",
  "start": true,
  "documents": [{ "name": "Contrato.pdf", "base64": "<PDF_BASE64>" }],
  "users": [{
    "name": "ANA PEREZ LOPEZ",
    "email": "ana.perez@ejemplo.com",
    "groups": ["Firmantes"],
    "prefilledItems": [{ "target": "documentNumber", "value": { "text": "99999000" } }]
  }],
  "templateOptions": {
    "stages": [{
      "groups": [{
        "name": "Firmantes",
        "type": "signers",
        "documentType": "pe-dni",
        "liveness3D": true,
        "documentProvider": "3d",
        "livenessVariant": "spark",
        "documentValidations": ["verify-id-number", "expiration-date"],
        "prefilledActive": true,
        "disableNotification": true,
        "disableTerms": true
      }]
    }]
  }
}
```

DNI | Qué ocurre | Código
--------- | ----------- | -----------
`99999000` | La captura y la validación aprueban | éxito
`99999101` | La prueba de vida no pasa | `livenessinput`: `NotPassed`
`99999102` | El rostro no coincide con el retrato del DNI | `livenessinput`: `NotAMatch`
`99999103` | El documento es una fotocopia | `livenessinput`: `NotPassed` (`photocopy`)
`99999104` | El documento es ilegible | `livenessinput`: `InvalidIdInfo`
`99999105` | La foto es de una pantalla | `livenessinput`: `NotPassed` (`screen_replay`)
`99999106` | El documento no se ve completo | `livenessinput`: `NotPassed` (`document_incomplete`)
`99999107` | El retrato del documento fue reemplazado | `livenessinput`: `NotPassed` (`portrait_replaced`)
`99999108` | Los datos impresos fueron alterados | `livenessinput`: `NotPassed` (`labels_modified`)
`99999111` | La captura simula un pasaporte sobre un flujo de DNI | `livenessinput`: `InvalidDocumentInfo`
`99999112` | La captura simula una cédula de otro país | `livenessinput`: `InvalidDocumentInfo`
`99999201` | El número leído no coincide con el prellenado | `checklabels`: `unmatchedInputText`
`99999203` | El documento está vencido | `checklabels`: `NotValidExpirationDateInIdCard`
`99999207` | El documento no trae fecha de vencimiento | `checklabels`: `ExpirationDateNotDetected`
`99999901` | El primer intento no pasa la prueba de vida. El segundo aprueba, con el mismo número | `livenessinput`: `NotPassed`, luego éxito
`99999902` | El primer intento es una foto de pantalla. El segundo aprueba, con el mismo número | `livenessinput`: `NotPassed` (`screen_replay`), luego éxito

Para ver `InvalidIdType` con `99999111`, agrega `"idTypes": ["ID Card"]` al grupo. Para ver `InvalidCountry` con `99999112`, agrega `"countries": ["PER"]`. Sin ese filtro, ambos responden `InvalidDocumentInfo`.

`99999103` y `99999105` a `99999108` rechazan la captura con el motivo de integridad aunque la cuenta no tenga esa evaluación activada. `idDocumentIntegrity` no cambia ese resultado.


<div></div>

### Perú: captura 3D, RENIEC y comparación facial

Consulta RENIEC, cruza el contenido del DNI y compara el rostro con la foto de RENIEC.

```json
{
  "title": "Sandbox PE RENIEC",
  "language": "es",
  "start": true,
  "documents": [{ "name": "Contrato.pdf", "base64": "<PDF_BASE64>" }],
  "users": [{
    "name": "ANA PEREZ LOPEZ",
    "email": "ana.perez@ejemplo.com",
    "groups": ["Firmantes"],
    "prefilledItems": [{ "target": "documentNumber", "value": { "text": "99999000" } }]
  }],
  "templateOptions": {
    "stages": [{
      "groups": [{
        "name": "Firmantes",
        "type": "signers",
        "documentType": "pe-dni",
        "liveness3D": true,
        "documentProvider": "3d",
        "livenessVariant": "spark",
        "documentValidations": ["verify-id-number", "verify-content-reniec", "expiration-date"],
        "facematch": ["reniec", "liveness"],
        "prefilledActive": true,
        "disableNotification": true,
        "disableTerms": true
      }]
    }]
  }
}
```

DNI | Qué ocurre | Código
--------- | ----------- | -----------
`99999000` | Captura, RENIEC, contenido y comparación facial aprueban | éxito
`99999202` | Los nombres leídos en el DNI no coinciden con RENIEC | `checklabels`: `IdNamesDoNotMatch`
`99999301` | El DNI no existe en RENIEC | `reniec`: `ReniecFailed`
`99999302` | El DNI está cancelado | `reniec`: `NotAllowedCancellation`
`99999303` | El grado de instrucción no está permitido | `reniec`: `InvalidInstructionGrade`
`99999304` | El DNI tiene una restricción | `reniec`: `NotAllowedRestriction`
`99999401` | El rostro no coincide con la foto de RENIEC | `facematch`: `NotAMatch`
`99999402` | No hay rostro en la foto de RENIEC | `facematch`: `SourceFaceNotFound`
`99999403` | No hay rostro en la captura | `facematch`: `TargetFaceNotFound`
`99999404` | Se detecta una mascarilla | `facematch`: `FacemasksDetected`
`99999405` | La comparación queda marcada como fraude y no pide una nueva captura hasta que se descarte el fraude | `facematch`: `MarkedAsFraud`
`99999406` | La comparación facial responde un error | `facematch`: `FaceMatchError`

`99999305` aprueba con este request, porque el contrato permite observaciones. Para rechazarla, agrega en el usuario `"metadata": { "keynuaAllowObservation": false }` y usa el DNI `99999305`. El ítem `reniec` responde `NotAllowedObservation`.

Si pruebas `99999201` o `99999203` con este request, la comparación es contra RENIEC y los códigos pasan a `IdNumberDoesNotMatch` e `IdExpirationDateDoesNotMatch`.


<div></div>

### Perú: fecha de nacimiento contra RENIEC

```json
{
  "title": "Sandbox PE nacimiento",
  "language": "es",
  "start": true,
  "documents": [{ "name": "Contrato.pdf", "base64": "<PDF_BASE64>" }],
  "users": [{
    "name": "ANA PEREZ LOPEZ",
    "email": "ana.perez@ejemplo.com",
    "groups": ["Firmantes"],
    "prefilledItems": [{ "target": "documentNumber", "value": { "text": "99999204" } }]
  }],
  "templateOptions": {
    "stages": [{
      "groups": [{
        "name": "Firmantes",
        "type": "signers",
        "documentType": "pe-dni",
        "liveness3D": true,
        "documentProvider": "3d",
        "livenessVariant": "spark",
        "documentValidations": ["verify-id-number", "verify-content-reniec", "birth-date"],
        "prefilledActive": true,
        "disableNotification": true,
        "disableTerms": true
      }]
    }]
  }
}
```

DNI | Qué ocurre | Código
--------- | ----------- | -----------
`99999204` | La fecha de nacimiento del DNI no coincide con RENIEC | `checklabels`: `IdBirthDateDoesNotMatch`
`99999205` | El DNI no trae fecha de nacimiento | `checklabels`: `BirthDateNotDetected`


<div></div>

### Perú: edad mínima sin RENIEC

No actives `birth-date` en este request. Esa validación corre antes y cambia el código de `99999205`.

```json
{
  "title": "Sandbox PE edad minima",
  "language": "es",
  "start": true,
  "documents": [{ "name": "Contrato.pdf", "base64": "<PDF_BASE64>" }],
  "users": [{
    "name": "ANA PEREZ LOPEZ",
    "email": "ana.perez@ejemplo.com",
    "groups": ["Firmantes"],
    "prefilledItems": [{ "target": "documentNumber", "value": { "text": "99999206" } }]
  }],
  "templateOptions": {
    "stages": [{
      "groups": [{
        "name": "Firmantes",
        "type": "signers",
        "documentType": "pe-dni",
        "liveness3D": true,
        "documentProvider": "3d",
        "livenessVariant": "spark",
        "documentValidations": ["verify-id-number"],
        "validateMinAge": 18,
        "prefilledActive": true,
        "disableNotification": true,
        "disableTerms": true
      }]
    }]
  }
}
```

DNI | Qué ocurre | Código
--------- | ----------- | -----------
`99999206` | La fecha simulada corresponde a un menor de edad | `checklabels`: `NotValidMinAge`
`99999205` | El documento no trae fecha de nacimiento para calcular la edad | `checklabels`: `BirthDayNotDetected`


<div></div>

### Perú: ID Perú

Un DNI `99999` no existe en la app de RENIEC, así que ese paso no se completa en la app. En el widget, el paso explica que el documento es simulado y muestra el botón **Continuar con el resultado de prueba**. Al pulsarlo se envía el resultado que corresponde a ese DNI.

Solo ID Perú, sin captura del DNI. Cubre `99999000` y `99999502` a `99999514`. ID Perú más la captura del DNI sirve para `99999501`: la sesión aprueba con otros nombres y, al terminar la captura, el cruce responde `checklabels`: `IdNamesDoNotMatch`.

```json
{
  "title": "Sandbox ID Peru",
  "language": "es",
  "start": true,
  "documents": [{ "name": "Contrato.pdf", "base64": "<PDF_BASE64>" }],
  "users": [{
    "name": "ANA PEREZ LOPEZ",
    "email": "ana.perez@ejemplo.com",
    "groups": ["Firmantes"],
    "prefilledItems": [{ "target": "documentNumber", "value": { "text": "99999506" } }]
  }],
  "templateOptions": {
    "stages": [{
      "groups": [{
        "name": "Firmantes",
        "type": "signers",
        "documentType": "pe-dni",
        "documentSides": "none",
        "signatureTypes": ["reniec-idaas"],
        "prefilledActive": true,
        "disableNotification": true,
        "disableTerms": true
      }]
    }]
  }
}
```

```json
{
  "title": "Sandbox ID Peru nombres",
  "language": "es",
  "start": true,
  "documents": [{ "name": "Contrato.pdf", "base64": "<PDF_BASE64>" }],
  "users": [{
    "name": "ANA PEREZ LOPEZ",
    "email": "ana.perez@ejemplo.com",
    "groups": ["Firmantes"],
    "prefilledItems": [{ "target": "documentNumber", "value": { "text": "99999501" } }]
  }],
  "templateOptions": {
    "stages": [{
      "groups": [{
        "name": "Firmantes",
        "type": "signers",
        "documentType": "pe-dni",
        "liveness3D": true,
        "documentProvider": "3d",
        "livenessVariant": "spark",
        "signatureTypes": ["reniec-idaas"],
        "prefilledActive": true,
        "disableNotification": true,
        "disableTerms": true
      }]
    }]
  }
}
```

DNI | Qué ocurre al continuar | Código
--------- | ----------- | -----------
`99999000` | La sesión aprueba | `reniec-idaas`: éxito
`99999502` | El DNI de la sesión no es el escrito | `reniec-idaas`: `InvalidSessionData`
`99999503` | La sesión no pertenece a este contrato | `reniec-idaas`: `InvalidSessionData`
`99999504` | La verificación todavía no empieza | `reniec-idaas`: `InvalidSessionData`
`99999505` | La verificación sigue en proceso | `reniec-idaas`: `InvalidSessionData`
`99999506` | La verificación fue cancelada o rechazada | `reniec-idaas`: `InvalidSessionData`
`99999507` | Falló el canje del token | `reniec-idaas`: `InvalidSessionData`
`99999508` | El token no se pudo validar | `reniec-idaas`: `InvalidSessionData`
`99999509` | No se obtuvo la información de la persona | `reniec-idaas`: `InvalidSessionData`
`99999510` | RENIEC informa que el DNI verificado no coincide | `reniec-idaas`: `InvalidSessionData`
`99999511` | La verificación expiró | `reniec-idaas`: `InvalidSessionData`
`99999512` | Falló el procesamiento de la respuesta | `reniec-idaas`: `InvalidSessionData`
`99999513` | No se pudo consultar ID Perú | `reniec-idaas`: `InternalError`
`99999514` | El primer intento queda cancelado. El segundo aprueba | `reniec-idaas`: `InvalidSessionData`, luego éxito


<div></div>

### México: captura 3D de INE, CURP y vencimiento

```json
{
  "title": "Sandbox MX captura",
  "language": "es",
  "start": true,
  "documents": [{ "name": "Contrato.pdf", "base64": "<PDF_BASE64>" }],
  "users": [{
    "name": "ANA PEREZ LOPEZ",
    "email": "ana.perez@ejemplo.com",
    "groups": ["Firmantes"],
    "prefilledItems": [{ "target": "documentNumber", "value": { "text": "SAND900115HDFBBB12" } }]
  }],
  "templateOptions": {
    "stages": [{
      "groups": [{
        "name": "Firmantes",
        "type": "signers",
        "documentType": "mx-ife",
        "liveness3D": true,
        "documentProvider": "3d",
        "livenessVariant": "spark",
        "documentValidations": ["verify-id-number", "expiration-date"],
        "prefilledActive": true,
        "disableNotification": true,
        "disableTerms": true
      }]
    }]
  }
}
```

CURP | Qué ocurre | Código
--------- | ----------- | -----------
`SAND900115HDFBBB12` | La captura y la validación aprueban | éxito
`SAND900115HDFBCD12` | La prueba de vida no pasa | `livenessinput`: `NotPassed`
`SAND900115HDFBCF16` | El rostro no coincide con el retrato de la INE | `livenessinput`: `NotAMatch`
`SAND900115HDFBCH10` | El documento es ilegible | `livenessinput`: `InvalidIdInfo`
`SAND900115HDFBCJ14` | La captura simula un documento de otro país | `livenessinput`: `InvalidDocumentInfo`
`SAND900115HDFBCL18` | El número leído no coincide con la CURP prellenada | `checklabels`: `unmatchedInputText`
`SAND900115HDFBCV15` | El primer intento no pasa la prueba de vida. El segundo aprueba | `livenessinput`: `NotPassed`, luego éxito
`SAND900115HDFBCX19` | El documento está vencido | `checklabels`: `NotValidExpirationDateInIdCard`
`SAND900115HDFBCZ13` | El documento es una fotocopia | `livenessinput`: `NotPassed` (`photocopy`)
`SAND900115HDFBGJ18` | La captura simula una licencia de conducir | `livenessinput`: `InvalidDocumentInfo`

Para ver `InvalidCountry` con `SAND900115HDFBCJ14`, cambia `documentType` a `global` y agrega `"countries": ["MEX"]`.


<div></div>

### México: captura 3D e identidad nacional

Consulta la CURP y cruza los nombres. El nombre del usuario es obligatorio en un contrato, así que `SAND900115HDFBCN12` se prueba con este mismo request.

```json
{
  "title": "Sandbox MX identidad",
  "language": "es",
  "start": true,
  "documents": [{ "name": "Contrato.pdf", "base64": "<PDF_BASE64>" }],
  "users": [{
    "name": "ANA PEREZ LOPEZ",
    "email": "ana.perez@ejemplo.com",
    "groups": ["Firmantes"],
    "prefilledItems": [{ "target": "documentNumber", "value": { "text": "SAND900115HDFBBB12" } }]
  }],
  "templateOptions": {
    "stages": [{
      "groups": [{
        "name": "Firmantes",
        "type": "signers",
        "documentType": "mx-ife",
        "liveness3D": true,
        "documentProvider": "3d",
        "livenessVariant": "spark",
        "officialIdentitySource": "mx-id",
        "documentValidations": ["verify-id-number", "verify-content-nat-id", "expiration-date"],
        "prefilledActive": true,
        "disableNotification": true,
        "disableTerms": true
      }]
    }]
  }
}
```

CURP | Qué ocurre | Código
--------- | ----------- | -----------
`SAND900115HDFBBB12` | Captura e identidad aprueban | éxito
`SAND900115HDFBCN12` | Los nombres leídos no coinciden con el nombre del firmante | `nationalidentities`: `DifferentSignerName`
`SAND900115HDFBCX19` | El documento está vencido | `checklabels`: `NotValidExpirationDateInIdCard`
`SAND900115HDFBDB14` | La CURP no se puede validar | `nationalidentities`: `InvalidCurp`
`SAND900115HDFBDF12` | Los nombres de la identidad no coinciden con el documento | `checklabels`: `IdNamesDoNotMatch`
`SAND900115HDFBDH16` | La consulta de identidad falla | `nationalidentities`: `ServiceError`


<div></div>

### México: validación de INE

```json
{
  "title": "Sandbox MX INE",
  "language": "es",
  "start": true,
  "documents": [{ "name": "Contrato.pdf", "base64": "<PDF_BASE64>" }],
  "users": [{
    "name": "ANA PEREZ LOPEZ",
    "email": "ana.perez@ejemplo.com",
    "groups": ["Firmantes"],
    "prefilledItems": [{ "target": "documentNumber", "value": { "text": "SAND900115HDFBFJ12" } }]
  }],
  "templateOptions": {
    "stages": [{
      "groups": [{
        "name": "Firmantes",
        "type": "signers",
        "documentType": "mx-ife",
        "liveness3D": true,
        "documentProvider": "3d",
        "livenessVariant": "spark",
        "documentValidations": ["verify-id-number"],
        "ineValidation": { "enabled": true },
        "prefilledActive": true,
        "disableNotification": true,
        "disableTerms": true
      }]
    }]
  }
}
```

CURP | Qué ocurre | Código
--------- | ----------- | -----------
`SAND900115HDFBCP13` | La INE se leyó sin código QR | `livenessinput`: `IneQrNotDetected`
`SAND900115HDFBCR17` | El tipo de credencial no se puede validar. El ítem termina en éxito con `success: false` | `inevalidation`: `InvalidINE`
`SAND900115HDFBCT11` | Faltan datos de la credencial. Con `continueOnError: true` el paso se salta con `IneSkipped` | `inevalidation`: `MissingData`
`SAND900115HDFBFJ12` | La credencial no está vigente. El ítem termina en éxito | `inevalidation`: éxito, `verified: false`
`SAND900115HDFBFL16` | La credencial no está en el padrón. Con `continueOnError: true` el ítem termina en éxito y `success` queda en `false` | `inevalidation`: `NotFound`
`SAND900115HDFBFN10` | El proveedor principal no responde y el respaldo verifica la credencial | `inevalidation`: éxito, `fallbackUsed: true`
`SAND900115HDFBFP11` | Los dos proveedores no responden. Con `continueOnError: true` el ítem termina en éxito y `success` queda en `false` | `inevalidation`: `ServiceError`


<div></div>

### México: FICO Score

El formulario pide un OTP real al correo de `users[0].email`. Usa la misma CURP en el prellenado y en el formulario. El score simulado de `SAND900115HDFBDJ10` es 300, por eso `minScore` va en 400.

Si solo quieres probar FICO, puedes quitar la captura 3D y dejar `documentType`, `documentSides: "none"`, `ficoScore`, `prefilledActive`, `disableNotification` y `disableTerms`.

```json
{
  "title": "Sandbox MX FICO",
  "language": "es",
  "start": true,
  "documents": [{ "name": "Contrato.pdf", "base64": "<PDF_BASE64>" }],
  "users": [{
    "name": "ANA PEREZ LOPEZ",
    "email": "tu-correo@ejemplo.com",
    "groups": ["Firmantes"],
    "prefilledItems": [{ "target": "documentNumber", "value": { "text": "SAND900115HDFBDJ10" } }]
  }],
  "templateOptions": {
    "stages": [{
      "groups": [{
        "name": "Firmantes",
        "type": "signers",
        "documentType": "mx-ife",
        "liveness3D": true,
        "documentProvider": "3d",
        "livenessVariant": "spark",
        "officialIdentitySource": "mx-id",
        "documentValidations": ["verify-id-number", "verify-content-nat-id"],
        "ficoScore": { "minScore": 400 },
        "prefilledActive": true,
        "disableNotification": true,
        "disableTerms": true
      }]
    }]
  }
}
```

CURP | Qué ocurre | Código
--------- | ----------- | -----------
`SAND900115HDFBDJ10` | El score es 300, por debajo de `minScore` | `ficoscore`: `FicoScoreInvalid`
`SAND900115HDFBDL14` | La consulta falla. Con `"maxSkipAttempts": 1` el reintento salta el paso | `ficoscore`: `FicoScoreFailed` o `MaxAttemptsReached`
`SAND900115HDFBDN18` | El primer envío falla. El segundo aprueba con score 720 | `ficoscore`: `FicoScoreFailed`, luego éxito


<div></div>

### México: documento distinto de la INE

La persona se identifica con un DNI peruano, un pasaporte, un carné de extranjería o una tarjeta de residente, y valida la CURP. No uses `prefilledActive` junto con `skipDocumentNumberInput`. La CURP se escribe en el campo del flujo.

```json
{
  "title": "Sandbox MX global",
  "language": "es",
  "start": true,
  "documents": [{ "name": "Contrato.pdf", "base64": "<PDF_BASE64>" }],
  "users": [{
    "name": "ANA PEREZ LOPEZ",
    "email": "ana.perez@ejemplo.com",
    "groups": ["Firmantes"]
  }],
  "templateOptions": {
    "stages": [{
      "groups": [{
        "name": "Firmantes",
        "type": "signers",
        "documentType": "global",
        "liveness3D": true,
        "documentProvider": "3d",
        "livenessVariant": "spark",
        "countries": ["MEX", "PER"],
        "idTypes": ["ID Card", "Passport", "Foreign ID"],
        "officialIdentitySource": "mx-id",
        "skipDocumentNumberInput": true,
        "documentValidations": ["verify-content-nat-id"],
        "disableNotification": true,
        "disableTerms": true
      }]
    }]
  }
}
```

CURP | Qué ocurre | Código
--------- | ----------- | -----------
`SAND900115HDFBGB12` | La captura simula un DNI peruano y la CURP aprueba | éxito
`SAND900115HDFBGD16` | La captura simula un pasaporte y la CURP aprueba | éxito
`SAND900115HDFBGF10` | La captura simula un carné de extranjería y la CURP aprueba | éxito
`SAND900115HDFBGH14` | La captura simula una tarjeta de residente en México y la CURP aprueba | éxito
`SAND900115HDFBGJ18` | La captura simula una licencia de conducir, que no está en `idTypes` | `livenessinput`: `InvalidIdType`
`SAND900115HDFBGL12` | El documento pasa y la CURP pertenece a otra persona | `checklabels`: `IdNamesDoNotMatch`
`SAND900115HDFBGN16` | El primer intento rechaza la CURP. El segundo, reenviando documento y CURP, aprueba | `nationalidentities`: `InvalidCurp`, luego éxito

Si también envías `"ineValidation": { "enabled": true, "continueOnError": true }`, la validación de INE se salta con `IneSkipped` cuando el documento capturado no es una INE.

Listas PLD y verificación de empleo no se arman en un contrato. Esas siete CURP están en [Escenarios para Verificación de identidad](#escenarios-para-verificacion-de-identidad).

## Escenarios para Verificación de identidad

`PUT https://api.stg.keynua.com/identity-verification/v1`

El número va en `documentNumber`, salvo cuando el flujo pide escribir la CURP durante la captura. `disableInitialNotification: true` evita el correo de inicio. No envíes `disableTerms` salvo que tu cuenta permita omitir los términos: si no, la API responde `400`.

`ficoScore`, `getPldCheck` y `employmentVerification` piden `userEmail` o `userPhone`, porque el OTP sigue siendo real.


<div></div>

### Perú: rostro 3D, RENIEC y comparación facial

Pide la prueba de vida, consulta RENIEC y compara el rostro con la foto de RENIEC. No pide la foto del DNI.

```json
{
  "title": "Sandbox PE-1",
  "type": "liveness",
  "documentType": "pe-dni",
  "livenessVariant": "spark",
  "documentNumber": "99999000",
  "disableInitialNotification": true
}
```

DNI | Qué ocurre | Código
--------- | ----------- | -----------
`99999000` | Rostro, RENIEC y comparación facial aprueban | éxito
`99999101` | La prueba de vida no pasa | `livenessinput`: `NotPassed`
`99999901` | El primer intento no pasa la prueba de vida. El segundo aprueba | `livenessinput`: `NotPassed`, luego éxito
`99999301` | El DNI no existe en RENIEC | `reniec`: `ReniecFailed`
`99999302` | El DNI está cancelado | `reniec`: `NotAllowedCancellation`
`99999401` | El rostro no coincide con la foto de RENIEC | `facematch`: `NotAMatch`
`99999402` | No hay rostro en la foto de RENIEC | `facematch`: `SourceFaceNotFound`
`99999403` | No hay rostro en la captura | `facematch`: `TargetFaceNotFound`
`99999404` | Se detecta una mascarilla | `facematch`: `FacemasksDetected`
`99999405` | La comparación queda marcada como fraude y no pide una nueva captura hasta que se descarte el fraude | `facematch`: `MarkedAsFraud`
`99999406` | La comparación facial responde un error | `facematch`: `FaceMatchError`

`99999303` también usa este request y responde `reniec`: `InvalidInstructionGrade` cuando la cuenta tiene activa la validación de grado de instrucción. Si esa validación está apagada, el DNI aprueba.


<div></div>

### Perú: captura 3D del DNI sin RENIEC

`disableReniec: true` omite RENIEC y pide la foto del DNI. Valida el número y el vencimiento contra `documentNumber`.

```json
{
  "title": "Sandbox PE-2",
  "type": "liveness",
  "documentType": "pe-dni",
  "livenessVariant": "spark",
  "documentNumber": "99999000",
  "disableReniec": true,
  "disableInitialNotification": true
}
```

DNI | Qué ocurre | Código
--------- | ----------- | -----------
`99999000` | La captura y la validación aprueban | éxito
`99999102` | El rostro no coincide con el retrato del DNI | `livenessinput`: `NotAMatch`
`99999103` | El documento es una fotocopia | `livenessinput`: `NotPassed` (`photocopy`)
`99999104` | El documento es ilegible | `livenessinput`: `InvalidIdInfo`
`99999105` | La foto es de una pantalla | `livenessinput`: `NotPassed` (`screen_replay`)
`99999106` | El documento no se ve completo | `livenessinput`: `NotPassed` (`document_incomplete`)
`99999107` | El retrato del documento fue reemplazado | `livenessinput`: `NotPassed` (`portrait_replaced`)
`99999108` | Los datos impresos fueron alterados | `livenessinput`: `NotPassed` (`labels_modified`)
`99999111` | La captura simula un pasaporte | `livenessinput`: `InvalidDocumentInfo`
`99999112` | La captura simula una cédula de otro país | `livenessinput`: `InvalidDocumentInfo`
`99999201` | El número leído no coincide con `documentNumber` | `checklabels`: `unmatchedInputText`
`99999203` | El documento está vencido | `checklabels`: `NotValidExpirationDateInIdCard`
`99999207` | El documento no trae fecha de vencimiento | `checklabels`: `ExpirationDateNotDetected`
`99999902` | El primer intento es una foto de pantalla. El segundo aprueba | `livenessinput`: `NotPassed` (`screen_replay`), luego éxito

Agrega `"idTypes": ["ID Card"]` con `99999111` para obtener `InvalidIdType`. Agrega `"countries": ["PER"]` con `99999112` para obtener `InvalidCountry`. Los rechazos de integridad (`99999103`, `99999105` a `99999108`) salen de la captura simulada; `idDocumentIntegrity` no cambia ese resultado.


<div></div>

### Perú: captura 3D del DNI con RENIEC

`validateDocument: true` pide la foto del DNI y la compara con RENIEC. `99999202` es el caso de nombres distintos.

```json
{
  "title": "Sandbox PE-3",
  "type": "liveness",
  "documentType": "pe-dni",
  "livenessVariant": "spark",
  "documentNumber": "99999202",
  "validateDocument": true,
  "disableInitialNotification": true
}
```

DNI | Qué ocurre | Código
--------- | ----------- | -----------
`99999202` | Los nombres leídos no coinciden con RENIEC | `checklabels`: `IdNamesDoNotMatch`

Con este mismo request, `99999201` compara el número contra RENIEC y responde `IdNumberDoesNotMatch`.


<div></div>

### Perú: ID Perú

Igual que en contratos, la app de RENIEC no acepta un DNI `99999`. En el widget, la persona continúa con el botón de resultado de prueba. Los resultados son los de [Perú: ID Perú en contratos](#peru-id-peru).

Solo ID Perú. Cubre `99999000` y `99999502` a `99999514`.

```json
{
  "title": "Sandbox ID Peru",
  "type": "idperu",
  "documentType": "pe-dni",
  "documentNumber": "99999506",
  "disableInitialNotification": true
}
```

ID Perú más la captura del DNI. `99999501` aprueba la sesión con otros nombres y el cruce responde `checklabels`: `IdNamesDoNotMatch`.

```json
{
  "title": "Sandbox ID Peru nombres",
  "type": "liveness",
  "documentType": "pe-dni",
  "livenessVariant": "spark",
  "documentNumber": "99999501",
  "reniecIdaas": true,
  "disableInitialNotification": true
}
```

Estos cinco DNI existen en el catálogo y aprueban en una verificación de identidad, porque este endpoint no arma esa validación. Pruébalos en [Escenarios para Contratos](#escenarios-para-contratos): `99999204`, `99999205`, `99999206`, `99999304` y `99999305`.


<div></div>

### México: captura 3D de INE sin consulta de CURP

Este es el request que dispara `SAND900115HDFBCL18`. Si activas la identidad nacional, el número deja de compararse contra el texto prellenado.

```json
{
  "title": "Sandbox MX-1",
  "type": "liveness",
  "documentType": "mx-ife",
  "livenessVariant": "spark",
  "documentNumber": "SAND900115HDFBBB12",
  "disableInitialNotification": true
}
```

CURP | Qué ocurre | Código
--------- | ----------- | -----------
`SAND900115HDFBBB12` | La captura y la validación aprueban | éxito
`SAND900115HDFBCD12` | La prueba de vida no pasa | `livenessinput`: `NotPassed`
`SAND900115HDFBCF16` | El rostro no coincide con el retrato de la INE | `livenessinput`: `NotAMatch`
`SAND900115HDFBCH10` | El documento es ilegible | `livenessinput`: `InvalidIdInfo`
`SAND900115HDFBCJ14` | La captura simula un documento de otro país | `livenessinput`: `InvalidDocumentInfo`
`SAND900115HDFBCL18` | El número leído no coincide con `documentNumber` | `checklabels`: `unmatchedInputText`
`SAND900115HDFBCV15` | El primer intento no pasa la prueba de vida. El segundo aprueba | `livenessinput`: `NotPassed`, luego éxito
`SAND900115HDFBCZ13` | El documento es una fotocopia | `livenessinput`: `NotPassed` (`photocopy`)
`SAND900115HDFBGJ18` | La captura simula una licencia de conducir | `livenessinput`: `InvalidDocumentInfo`

Para `InvalidCountry`, cambia `documentType` a `global`, agrega `"countries": ["MEX"]` y usa `SAND900115HDFBCJ14`. Para el vencimiento sin consulta de CURP, agrega `"documentExpirationDate": true` y usa `SAND900115HDFBCX19`. El código es `checklabels`: `NotValidExpirationDateInIdCard`.


<div></div>

### México: identidad nacional

`officialIdentitySource: "mx-id"` consulta la CURP. Puedes enviarla en `documentNumber` o escribirla durante la captura.

```json
{
  "title": "Sandbox MX-2",
  "type": "liveness",
  "documentType": "mx-ife",
  "livenessVariant": "spark",
  "officialIdentitySource": "mx-id",
  "disableInitialNotification": true
}
```

CURP | Qué ocurre | Código
--------- | ----------- | -----------
`SAND900115HDFBBB12` | Captura e identidad aprueban | éxito
`SAND900115HDFBCX19` | El documento está vencido | `checklabels`: `NotValidExpirationDateInIdCard`
`SAND900115HDFBDB14` | La CURP no se puede validar | `nationalidentities`: `InvalidCurp`
`SAND900115HDFBDF12` | Los nombres de la identidad no coinciden con el documento | `checklabels`: `IdNamesDoNotMatch`
`SAND900115HDFBDH16` | La consulta de identidad falla | `nationalidentities`: `ServiceError`

`SAND900115HDFBCN12` compara los nombres del documento con el nombre de la persona. Agrega `"userFullName": "ANA PEREZ LOPEZ"` a este request. Sin ese nombre, la comparación no corre. El código es `nationalidentities`: `DifferentSignerName`.


<div></div>

### México: validación de INE

```json
{
  "title": "Sandbox MX-3",
  "type": "liveness",
  "documentType": "mx-ife",
  "livenessVariant": "spark",
  "documentNumber": "SAND900115HDFBFJ12",
  "ineValidation": { "enabled": true },
  "disableInitialNotification": true
}
```

CURP | Qué ocurre | Código
--------- | ----------- | -----------
`SAND900115HDFBCP13` | La INE se leyó sin código QR | `livenessinput`: `IneQrNotDetected`
`SAND900115HDFBCR17` | El tipo de credencial no se puede validar | `inevalidation`: `InvalidINE`
`SAND900115HDFBCT11` | Faltan datos de la credencial. Con `continueOnError: true` el paso se salta con `IneSkipped` | `inevalidation`: `MissingData`
`SAND900115HDFBFJ12` | La credencial no está vigente. El ítem termina en éxito | `inevalidation`: éxito, `verified: false`
`SAND900115HDFBFL16` | La credencial no está en el padrón. Con `continueOnError: true` el ítem termina en éxito y `success` queda en `false` | `inevalidation`: `NotFound`
`SAND900115HDFBFN10` | El proveedor principal no responde y el respaldo verifica la credencial | `inevalidation`: éxito, `fallbackUsed: true`
`SAND900115HDFBFP11` | Los dos proveedores no responden. Con `continueOnError: true` el ítem termina en éxito y `success` queda en `false` | `inevalidation`: `ServiceError`


<div></div>

### México: FICO Score

El OTP del correo es real. Usa la misma CURP en el formulario.

```json
{
  "title": "Sandbox MX-4",
  "type": "liveness",
  "documentType": "mx-ife",
  "livenessVariant": "spark",
  "officialIdentitySource": "mx-id",
  "userEmail": "tu-correo@ejemplo.com",
  "ficoScore": { "minScore": 400 },
  "disableInitialNotification": true
}
```

CURP | Qué ocurre | Código
--------- | ----------- | -----------
`SAND900115HDFBDJ10` | El score es 300, por debajo de `minScore` | `ficoscore`: `FicoScoreInvalid`
`SAND900115HDFBDL14` | La consulta falla. Con `"maxSkipAttempts": 1` el reintento salta el paso | `ficoscore`: `FicoScoreFailed` o `MaxAttemptsReached`
`SAND900115HDFBDN18` | El primer envío falla. El segundo aprueba con score 720 | `ficoscore`: `FicoScoreFailed`, luego éxito


<div></div>

### México: listas PLD

El OTP del correo es real. Una coincidencia no detiene la verificación.

```json
{
  "title": "Sandbox MX-5",
  "type": "liveness",
  "documentType": "mx-ife",
  "livenessVariant": "spark",
  "officialIdentitySource": "mx-id",
  "userEmail": "tu-correo@ejemplo.com",
  "getPldCheck": {},
  "disableInitialNotification": true
}
```

CURP | Qué ocurre | Código
--------- | ----------- | -----------
`SAND900115HDFBFB16` | Hay una coincidencia en una lista. El paso termina en éxito y el flujo sigue | `getpldcheck`: éxito, con coincidencia
`SAND900115HDFBFD10` | El proveedor responde un error de negocio y el paso se salta | `getpldcheck`: `FetchFailed`
`SAND900115HDFBFF14` | El proveedor principal no responde y el respaldo responde sin coincidencia | `getpldcheck`: éxito, `fallbackUsed: true`
`SAND900115HDFBFH18` | Los dos proveedores no responden y el paso se salta | `getpldcheck`: `FetchFailed`


<div></div>

### México: verificación de empleo

El OTP del correo es real.

```json
{
  "title": "Sandbox MX-6",
  "type": "liveness",
  "documentType": "mx-ife",
  "livenessVariant": "spark",
  "officialIdentitySource": "mx-id",
  "userEmail": "tu-correo@ejemplo.com",
  "employmentVerification": { "minutesTimeout": 1 },
  "disableInitialNotification": true
}
```

CURP | Qué ocurre | Código
--------- | ----------- | -----------
`SAND900115HDFBDR13` | La persona no tiene un empleo activo. El paso termina en éxito | `employmentverification`: éxito
`SAND900115HDFBDT17` | La consulta falla | `employmentverification`: `EmploymentVerificationError`
`SAND900115HDFBDV11` | La consulta expira y el paso se salta | `employmentverification`: `Timeout`


<div></div>

### México: documento distinto de la INE

La CURP se escribe durante la captura o se envía en `documentNumber`.

```json
{
  "title": "Sandbox MX-7",
  "type": "liveness",
  "documentType": "global",
  "livenessVariant": "spark",
  "countries": ["MEX", "PER"],
  "idTypes": ["ID Card", "Passport", "Foreign ID"],
  "officialIdentitySource": "mx-id",
  "disableInitialNotification": true
}
```

CURP | Qué ocurre | Código
--------- | ----------- | -----------
`SAND900115HDFBGB12` | La captura simula un DNI peruano y la CURP aprueba | éxito
`SAND900115HDFBGD16` | La captura simula un pasaporte y la CURP aprueba | éxito
`SAND900115HDFBGF10` | La captura simula un carné de extranjería y la CURP aprueba | éxito
`SAND900115HDFBGH14` | La captura simula una tarjeta de residente en México y la CURP aprueba | éxito
`SAND900115HDFBGJ18` | La captura simula una licencia de conducir, que no está en `idTypes` | `livenessinput`: `InvalidIdType`
`SAND900115HDFBGL12` | El documento pasa y la CURP pertenece a otra persona | `checklabels`: `IdNamesDoNotMatch`
`SAND900115HDFBGN16` | El primer intento rechaza la CURP. El segundo aprueba | `nationalidentities`: `InvalidCurp`, luego éxito

Si también envías `"ineValidation": { "enabled": true, "continueOnError": true }`, la validación de INE se salta con `IneSkipped` cuando el documento capturado no es una INE.

## Límites

* El OTP y los errores del formulario de domicilio se comportan como en un flujo real.
* Estos números no producen `NotValidMaxAge`, `SourceIsTooSmall`, `BackRequired` en un DNI peruano ni `InvalidVerificationDigit`.
* PLD y empleo solo se disparan en una verificación de identidad. Fecha de nacimiento, edad mínima, restricción y observación de RENIEC solo se disparan en un contrato, con el request indicado arriba.

# Contratos
El API de Contratos permite crear, ver y eliminar un contrato
## Propiedades de un Contrato

```json
{
	"id":"some:id",
	"accountId":"someone",
	"templateId":"template-id",
	"createdAt":"2021-01-24T02:52:41.426Z",
	"startedAt":"2021-01-24T02:52:42.347Z",
	"title":"Contract title",
	"description":"Description",
	"finishedAt":null,
	"deletedAt":null,
	"language":"es",
	"timezone": "America/Panama",
	"metadata":{
		"something":"any-value"
	},
	"reference":"reference",
	"shortCode":"12345",
	"expirationInHours":0,
	"users":User[],
	"groups":Group[],
	"documents":Document[],
	"items":Item[],
	"labels":[
		{
			"id":"11111111-1111-1111-1111-111111111111",
			"name":"Legal",
			"color":"#E5534B"
		}
	],
	"status":"pending_input"
}
```

Atributo | Tipo | Descripción
--------- | ----------- | -----------
id | string | Identificador único del contrato
accountId | string | Identificador único de la cuenta con la que se creó el contrato
templateId | string | Identificador del Template a usar
createdAt | string | Fecha de creación del contrato
startedAt | string | Fecha de inicio del contrato
title | string | Título del contrato
description | string | Descripción del contrato
finishedAt | string | Fecha de finalización del proceso de firma del contrato
deletedAt | string | Fecha de eliminación del contrato
language | string | Lenguaje del contrato
timezone | string | Huso horario para formatear las fechas de firma del contrato
metadata | object | Metadata del contrato
reference | string | Referencia del contrato. Este campo es usado como clave de búsqueda en la plataforma web de Keynua.
shortCode | string | Código corto del contrato para facilitar su identificación
expirationInHours | integer | Expiración del contrato en horas, a partir de la fecha de inicio del contrato.
expirationDatetime | string | Fecha y hora de expiración del contrato en UTC y formato ISO 8601. Ejemplo: `2021-06-17T19:53:58.551Z`.
users | array | [Usuarios](#propiedades-de-un-usuario) del contrato
groups | array | [Grupos](#propiedades-de-un-grupo) del contrato
documents | array | [Documentos](#propiedades-de-un-documento) del contrato
items | array | [Items](#items-del-contrato) del contrato
status | string | [Estado del contrato](#estados-del-contrato) actual
alerts | array | Arreglo de [Alertas](#propiedades-de-una-alerta) del contrato
labels | array | `optional` [Etiquetas](#etiquetas) asignadas. Cada elemento es un snapshot `{ id, name, color }` congelado al crear o actualizar el contrato. Si no hay etiquetas, el campo no aparece.

### Estados del Contrato

Valor | Descripción
--------- | -----------
pending_input | Estado inicial del contrato, cuando ha sido creado pero aún nadie ha comenzado el proceso de firma
working | Cuando los Items del contrato están en proceso de ejecución
pending_approval | Cuando existe un Item pendiente a ser aprobado manualmente por el dueño del contrato
contract_approval | Cuando la aprobación del contrato se encuentra en progreso
error | Cuando existe un error sin resolver en uno de los Items del contrato
deleted | Cuando el contrato ha sido eliminado
done | Cuando el contrato ha sido firmado por todos y ha finalizado correctamente

### Propiedades de un Usuario

```json
{
	"id":0,
	"name":"Manuel Silva",
	"email":"msilva@keynua.com",
	"phone":null,
	"groups":[
		"signers"
	],
	"token":"token-value",
	"state": "working",
	"idInfo": {
		"type": "pe-id",
		"idNumber": "12345678",
		"verificationDigit": "9",
		"names": "Juan",
		"lastName": "Perez Alvarez",
		"birthDate": "1992-11-20",
		"expirationDate": "2026-03-17",
		"address": "Some address"
	},
	"customFieldsInfo": {
		"id": "11111111-1111-1111-1111-111111111111",
		"name": "Datos laborales",
		"fields": {
			"department": { "value": "Legal", "label": "Departamento" },
			"level": { "value": 5, "label": "Nivel" },
			"region": { "value": "north", "label": "Región" }
		}
	}
}
```

Usuarios que firman el contrato.

Atributo | Tipo | Descripción
--------- | ----------- | -----------
id | integer | Identificador único del usuario en el contrato
name | string | El nombre del usuario
email | string | El correo electrónico del usuario
phone | string | El teléfono del usuario
groups | array | Nombre de los grupos a los que pertenece el usuario, normalmente siempre pertenece a un sólo grupo. El identificador del grupo será asignado por el equipo de Keynua
token | string | El token del usuario que se utilizará para realizar la firma. Por ejemplo para [enviar un archivo multimedia](#enviar-un-archivo-multimedia)
state | string | El [estado del usuario](#estados-del-usuario) dentro del contrato, basado en el estado de todos los items del usuario. Solo existe para contratos creados luego del 04/04/2022.
idInfo | string | Información de identidad del firmante. Esta información se devolverá solamente cuando el contrato haya finalizado y de momento aplica solamente para las Identificaciones con DNI Peruano. La información de la dirección (address) se devolverá solamente si el usuario también envía la parte trasera del DNI. Con ID Perú, solo trae `type: "pe-id"`, el DNI confirmado en `idNumber` y el nombre que devuelve RENIEC en `names`. Apellidos, fecha de nacimiento, vigencia y dirección vienen en `null`. La dirección que lee el OCR en un escaneo 3D no llega en este campo, sino en `ocrData` del item, como en [OCR y Prueba de vida 3D](#ocr-y-prueba-de-vida-3d).
customFieldsInfo | object | `optional` [Campos personalizados](#campos-personalizados) enviados al crear el contrato. Es un snapshot (`id`, `name`, `fields`) del grupo asignado a este firmante.

### Estados del Usuario

Valor | Descripción
--------- | -----------
pending | Estado inicial del usuario. Aún no ha enviado sus datos para la firma.
working | El usuario ya envió sus datos y estos están siendo procesados.
error | Alguno de los ítems del usuario ha presentado un error.
done | Todos los datos del usuario han sido validados y son correctos.

### Propiedades de un Grupo

```json
{
	"id":"signers",
	"name":"Firmantes",
	"description":"",
	"digitalSignature":false,
	"bulk":false
}
```

Grupos que existen en el contrato.

Atributo | Tipo | Descripción
--------- | ----------- | -----------
id | string | Identificador del grupo
name | string | El nombre del grupo
description | string | Descripción del grupo
digitalSignature | boolean | Flag que indica si el grupo realizará firma digital o no
bulk | boolean | Flag que indica si el grupo pertenece a Firma Múltiple o no

### Propiedades de un Documento

```json
{
	"id":0,
	"name":"DocumentPdf.pdf",
	"ext":"pdf",
	"sha":"pdf-hash",
	"size":3708,
	"type":"application/pdf",
	"url":"signed-url"
}
```

Los documentos que son firmados en el contrato.

Atributo | Tipo | Descripción
--------- | ----------- | -----------
id | integer | Identificador único del documento
name | string | Nombre del documento incluyendo su extensión
ext | string | Extensión del documento
sha | string | Código sha256 del documento
size | integer | Tamaño en bytes del documento
type | string | Tipo del documento
url | string | La URL para poder visualizar el documento

## Cavali

```json
{
  "banking": 4,
  "product": 41,
  "uniqueCode": "000123",
  "creditNumber": "CR-000123",
  "issuedDate": "2026-09-09",
  "expirationDate": "2027-09-09",
  "currency": 1,
  "amount": 15000,
  "domicile": "Av. Ejemplo 123, Lima",
  "client": {
    "userId": 0,
    "civilStatus": 1
  },
  "representatives": [],
  "guarantees": []
}
```

Cavali permite registrar un Pagaré electrónico y asociarlo a la firma de un contrato. Para crear un contrato con Pagaré, el proceso debe tener un Item Cavali y un Item de tipo text con el id `documentNumber`. Los datos del Pagaré se envían en `flags.cavaliData` al [crear el contrato](#crear-un-contrato).

<aside class="warning">Si quieres crear contratos con Pagarés electrónicos, debes contactar al equipo de soporte de Keynua</aside>

`cavaliData` describe roles, no personas. Cada rol (cliente, cónyuge, representante legal, garante) apunta a un participante del contrato mediante `userId`, que es la posición (desde 0) de esa persona en el arreglo `users`. El nombre, correo y número de documento de ese participante se toman de `users` y de su verificación de identidad, no de `cavaliData`. El valor `-1` indica que el rol no firma (cliente empresa o garante empresa); en ese caso el nombre y el documento sí viajan en `cavaliData`.

El Pagaré está compuesto por lo siguiente:

Atributo | Tipo | Descripción
--------- | ----------- | -----------
banking | integer | Código de banca asignado por CAVALI a su institución. `Requerido`
product | integer | Código de producto. CAVALI valida que pertenezca a la banca. `Requerido`
uniqueCode | string | Código único del Pagaré. Letras, números y guion, `Máximo 20 de longitud`. No puede repetirse dentro de su institución. `Requerido`
creditNumber | string | Número de crédito. Letras, números y guion, `Máximo 20 de longitud`
clientName | string | Nombre del cliente, `Máximo 100 de longitud`. Obligatorio cuando el cliente no firma (`client.userId: -1`); si firma, se toma del participante
domicile | string | Domicilio del cliente, `Máximo 100 de longitud`. También puede enviarse en `client.domicile`
issuedDate | string | Fecha de emisión. Formato: YYYY-MM-dd. Una fecha futura se ignora y CAVALI usa la fecha del registro
expirationDate | string | Fecha de vencimiento. Formato: YYYY-MM-dd. CAVALI exige que sea posterior a `issuedDate`
conditionJustSign | integer | Condición de solo firma. Puede tener los siguientes valores: 1 (si) | 2 (no)
special | integer | Indicador de pagaré especial. Puede tener los siguientes valores: 1 (si) | 2 (no). Si no se envía, CAVALI asume 2
currency | integer | Moneda del pagaré. Puede tener los siguientes valores: 1 (S/) | 2 (US$)
amount | double | Monto del pagaré. Mínimo 1
compensatoryInterestAmount | double | El interés compensatorio sobre el monto. Mínimo 1
periodOne | string | El período de capitalización 1, `Máximo 30 de longitud`
compensatoryInterestArrears | double | El interés compensatorio por el período de morosidad. Mínimo 1
periodTwo | string | El período de capitalización 2, `Máximo 30 de longitud`
interestArrears | double | Interés moratorio del periodo. Mínimo 1
periodThree | string | El período de capitalización 3, `Máximo 30 de longitud`
issuedPlace | string | Lugar de emisión, `Máximo 50 de longitud`
specialClauses | string | Las Cláusulas especiales que pueda contener el Pagaré, `Máximo 1000 de longitud`
token | string | El token de validación de firmas para proveedores, `Máximo 20 de longitud`
additionalField1 | string | Campo adicional 1, `Máximo 100 de longitud`
additionalField2 | string | Campo adicional 2, `Máximo 100 de longitud`
client | object | [Cliente](#cliente-cavali) del Pagaré. `Requerido`
representatives | array | Arreglo de [Representantes](#representantes-cavali) legales del cliente. Máximo 3
guarantees | array | Arreglo de [Garantías](#garantías-cavali) del cliente. Máximo 6

### Cliente Cavali

```json
{
  "clientName": "EMPRESA S.A.C.",
  "client": {
    "userId": -1,
    "typeDocument": 2,
    "numberDocument": "20123456789"
  },
  "representatives": [
    { "userId": 0 },
    { "userId": 1 }
  ]
}
```

El cliente del pagaré. El elemento está compuesto por:

Atributo | Tipo | Descripción
--------- | ----------- | -----------
userId | integer | Índice del participante en el atributo `users` al [crear contrato](#crear-un-contrato), o `-1` cuando el cliente no firma (empresa). `Requerido`
typeDocument | integer | Tipo de documento del cliente. Puede tener los siguientes valores: `1 (DNI)`, `2 (RUC)`, `3 (CARNET DE EXTRANJERÍA)`, `4 (PASAPORTE)`. Por defecto `1`
numberDocument | string | Número de documento. Obligatorio cuando `userId` es `-1`; si el cliente firma, se toma de su verificación de identidad. DNI: hasta 8 dígitos. RUC: exactamente 11 dígitos. CE o Pasaporte: 8 a 20 caracteres alfanuméricos
civilStatus | integer | Estado civil del cliente persona natural. Puede tener los siguientes valores: `1 (SOLTERO)`, `2 (CASADO)`, `3 (DIVORCIADO)`, `4 (VIUDO)`. No aplica a empresas (RUC)
clientName | string | Nombre o razón social, `Máximo 100 de longitud`. Obligatorio cuando `userId` es `-1`
domicile | string | Domicilio del cliente, `Máximo 100 de longitud`
spouse | object | Cónyuge del cliente: `{ "userId": n }`, donde `n` es el índice del cónyuge en `users`. Solo para persona natural con `civilStatus: 2`. Puede omitirse (separación de bienes)

### Representantes Cavali

Representante legal del cliente. Solo para cliente empresa (`typeDocument: 2`): mínimo 1, máximo 3. Un cliente persona natural no lleva representantes; si es casado, use `client.spouse`. El elemento está compuesto por:

Atributo | Tipo | Descripción
--------- | ----------- | -----------
userId | integer | Índice del participante en el atributo `users` al [crear contrato](#crear-un-contrato). El representante firma el pagaré en nombre de la empresa. `Requerido`

### Garantías Cavali

```json
{
  "guarantees": [
    {
      "userId": 1,
      "guaranteeType": 1,
      "civilStatus": 2,
      "spouse": { "userId": 2 },
      "representatives": []
    },
    {
      "userId": -1,
      "guaranteeType": 2,
      "businessName": "FIADOR S.A.",
      "numberDocument": "20987654321",
      "representatives": [ { "userId": 3 } ]
    }
  ]
}
```

Garantía del cliente (aval o fiador). Máximo 6 y cada persona o empresa puede ser garante una sola vez. El elemento está compuesto por:

Atributo | Tipo | Descripción
--------- | ----------- | -----------
userId | integer | Índice del participante en el atributo `users`, o `-1` cuando el garante no firma (empresa). `Requerido`
guaranteeType | integer | Tipo de garante. Puede tener los siguientes valores: `1 (AVAL)`, `2 (FIADOR)`. Por defecto `1`
civilStatus | integer | Estado civil. Puede tener los siguientes valores: `1 (SOLTERO)`, `2 (CASADO)`, `3 (DIVORCIADO)`, `4 (VIUDO)`. Obligatorio para garante persona natural que firma
businessName | string | Razón social del garante empresa. Obligatorio cuando `userId` es `-1`
numberDocument | string | Documento del garante empresa (un RUC son 11 dígitos). Obligatorio cuando `userId` es `-1`
domicile | string | Domicilio, `Máximo 100 de longitud`
spouse | object | Cónyuge del garante: `{ "userId": n }`. Solo persona natural con `civilStatus: 2`
representatives | array | Arreglo de [Representantes](#representantes-cavali) del garante. Obligatorio (mínimo 1) para garante con RUC. Máximo 3

### Combinaciones válidas

Cliente | typeDocument | civilStatus | spouse | representatives
--------- | ----------- | ----------- | ----------- | -----------
Persona natural soltera, divorciada o viuda | 1, 3 o 4 | 1, 3 o 4 | No | No
Persona natural casada | 1, 3 o 4 | 2 | Opcional | No
Empresa | 2 | No enviar | No | 1 a 3

Garante | Documento | civilStatus | spouse | representatives
--------- | ----------- | ----------- | ----------- | -----------
Persona natural soltera, divorciada o viuda | DNI, CE o Pasaporte | 1, 3 o 4 | No | No
Persona natural casada | DNI, CE o Pasaporte | 2 | Opcional | No
Empresa | RUC (11 dígitos) | No enviar | No | 1 a 3

<aside class="notice">Por compatibilidad, un cliente persona natural casado que envía exactamente un elemento en <code>representatives</code> y no envía <code>spouse</code> se acepta y ese participante se registra en CAVALI como cónyuge. Para nuevas integraciones use <code>client.spouse</code>.</aside>

### Validaciones de cavaliData

```json
{
  "type": "AppError",
  "code": "InvalidCavaliData",
  "message": "A non-RUC client cannot have legal representatives",
  "retryable": false
}
```

Si `cavaliData` no cumple alguna regla, el API de [crear contrato](#crear-un-contrato) responde `400` y el contrato no se crea. Las reglas de negocio responden con `code: InvalidCavaliData` y uno de los siguientes mensajes:

Mensaje | Cuándo ocurre | Cómo corregirlo
--------- | ----------- | -----------
The document number and the name of the client are required | `client.userId` es `-1` y falta `clientName` o `client.numberDocument` | Un cliente que no firma debe enviar nombre y documento
A RUC client cannot have civilStatus 'Casado' | Cliente con `typeDocument: 2` y `civilStatus: 2` | Las empresas no tienen estado civil: no envíe `civilStatus`
A RUC client cannot have spouse | Cliente con `typeDocument: 2` y `spouse` | Quite `spouse`
Only married clients can have spouse | `spouse` con `civilStatus` distinto de `2` | Envíe `civilStatus: 2` o quite `spouse`
A RUC client must have at least one legal representative | Cliente empresa sin `representatives` | Agregue al menos un representante legal
A client cannot have more than three legal representatives | Más de 3 elementos en `representatives` | CAVALI admite hasta 3
A non-RUC client cannot have legal representatives | Cliente persona natural con `representatives` | Solo las empresas tienen representantes. Si es casado, use `client.spouse`
A RUC guarantee cannot have civilStatus 'Casado' | Garante con RUC y `civilStatus: 2` | Las empresas no tienen estado civil
A RUC guarantee cannot have spouse | Garante con RUC y `spouse` | Quite `spouse`
Only married guarantees can have spouse | Garante con `spouse` y `civilStatus` distinto de `2` | Envíe `civilStatus: 2` o quite `spouse`
A guarantee cannot have more than three legal representatives | Más de 3 representantes en un garante | CAVALI admite hasta 3 por garante
A RUC guarantee must have at least one legal representative | Garante con RUC (11 dígitos) sin representantes | Agregue al menos un representante del garante
A promissory note cannot have more than six guarantees | Más de 6 elementos en `guarantees` | CAVALI admite hasta 6
A person cannot be a guarantor and surety at the same time | El mismo participante (`userId`) o el mismo `numberDocument` aparece dos veces en `guarantees` | Cada persona o empresa puede ser garante una sola vez

Los campos obligatorios, formatos y longitudes responden con estos códigos:

Code | Mensaje | Cuándo ocurre
--------- | ----------- | -----------
RequiredValue | the client is required | Falta el objeto `client`
RequiredAttribute | the &lt;campo&gt; attribute is required | Falta `banking`, `product`, `uniqueCode`, `client.userId`, el `userId` de un cónyuge o representante, el `civilStatus` de un garante que firma, o `businessName` / `numberDocument` de un garante que no firma
InvalidNumber | the &lt;campo&gt; value must be an integer / greater or equal than N / less or equal than N | Valor fuera de rango: `conditionJustSign`, `special`, `currency` (1 o 2), `civilStatus` (1 a 4), `typeDocument` (1 a 4), `guaranteeType` (1 o 2), montos e intereses menores a 1, `userId` negativo (solo `client.userId` y `guarantees[].userId` admiten `-1`)
InvalidString | the &lt;campo&gt; attribute must contain only letters, numbers or '-' | `uniqueCode`, `creditNumber` o `numberDocument` (CE, Pasaporte, garantes) con otros caracteres
InvalidString | the &lt;campo&gt; attribute must contain only digits | `client.numberDocument` con caracteres no numéricos cuando el tipo es DNI o RUC
InvalidDocumentNumber | the client.numberDocument for DNI must have at most 8 digits / for RUC must have exactly 11 digits / for CE or Passport must have between 8 and 20 characters | Longitud del documento del cliente fuera de lo permitido para su tipo
InvalidLengthAttribute | the &lt;campo&gt; attribute must have a length less than or equal to N | Texto más largo que el máximo permitido
InvalidDateFormat | the date format is invalid | `issuedDate` o `expirationDate` con formato no reconocido

## Crear un Contrato

```ruby
require 'uri'
require 'net/http'
require 'openssl'

url = URI("https://api.stg.keynua.com/contracts/v1")

http = Net::HTTP.new(url.host, url.port)
http.use_ssl = true
http.verify_mode = OpenSSL::SSL::VERIFY_NONE

request = Net::HTTP::Put.new(url)
request["authorization"] = 'YOUR-API-TOKEN-HERE'
request["x-api-key"] = 'YOUR-API-KEY-HERE'
request["content-type"] = 'application/json'
request.body = "{\n  \"title\": \"Contract created by API\",\n  \"language\": \"es\",\n  \"userEmailNotifications\": true,\n\t\"templateId\": \"keynua-peru-default\",\n  \"documents\": [\n    {\n      \"name\": \"DocumentPdf.pdf\",\n      \"base64\": \"YOUR-BASE64-PDF-HERE\"\n    }\n  ],\n  \"users\": [\n    {\n      \"name\": \"Manuel Silva\",\n      \"email\": \"msilva@keynua.com\",\n\t\t\"groups\": [ \"signers\" ]\n    }\n  ]\n}\n"

response = http.request(request)
puts response.read_body
```

```python
import http.client

conn = http.client.HTTPSConnection("api.stg.keynua.com")

payload = "{\n  \"title\": \"Contract created by API\",\n  \"language\": \"es\",\n  \"userEmailNotifications\": false,\n\t\"templateId\": \"keynua-peru-default\",\n  \"documents\": [\n    {\n      \"name\": \"DocumentPdf.pdf\",\n      \"base64\": \"YOUR-BASE64-PDF-HERE\"\n    }\n  ],\n  \"users\": [\n    {\n      \"name\": \"Manuel Silva\",\n      \"email\": \"msilva@keynua.com\",\n\t\t\"groups\": [ \"signers\" ]\n    }\n  ]\n}\n"

headers = {
    'x-api-key': "YOUR-API-KEY-HERE",
    'authorization': "YOUR-API-TOKEN-HERE",
    'content-type': "application/json"
    }

conn.request("PUT", "/contracts/v1", payload, headers)

res = conn.getresponse()
data = res.read()

print(data.decode("utf-8"))
```

```shell
curl --request PUT \
  --url https://api.stg.keynua.com/contracts/v1 \
  --header 'x-api-key: YOUR-API-KEY-HERE' \
  --header 'authorization: YOUR-API-TOKEN-HERE' \
  --header 'content-type: application/json' \
  --data '{
  "title": "Contract created by API",
  "language": "es",
  "userEmailNotifications": true,
  "templateId": "keynua-peru-default",
  "documents": [
    {
      "name": "DocumentPdf.pdf",
      "base64": "YOUR-BASE64-PDF-HERE"
    }
  ],
  "users": [
    {
      "name": "Manuel Silva",
      "email": "msilva@keynua.com",
	  "groups": [ "signers" ]
    }
  ],
  "flags": {
    "chosenNotificationOptions": [
      "email"
    ]
  }
}'
```

```javascript
const https = require("https");

const data = JSON.stringify({
  title: 'Contract created by API',
  language: 'es',
  userEmailNotifications: true,
  templateId: 'keynua-peru-default',
  documents: [
    {
      name: 'DocumentPdf.pdf',
      base64: 'YOUR-BASE64-PDF-HERE'
    },
  ],
  users: [
    {name: 'Manuel Silva', email: 'msilva@keynua.com', groups: ['signers']}
  ],
  flags: {
    chosenNotificationOptions: [
      "email"
    ]
  }
});

const options = {
  method: "PUT",
  hostname: "api.stg.keynua.com",
  path: "/contracts/v1",
  headers: {
    "x-api-key": "YOUR-API-KEY-HERE",
    "authorization": "YOUR-API-TOKEN-HERE",
    "content-type": "application/json",
    "content-length": data.length
  }
};

const req = https.request(options, function (res) {
  const chunks = [];

  res.on("data", function (chunk) {
    chunks.push(chunk);
  });

  res.on("end", function () {
    const body = Buffer.concat(chunks);
    console.log(body.toString());
  });
});


req.on('error', (error) => {
  console.error(error)
});

req.write(data);
req.end();
```

> Si el contrato fue creado satisfactoriamente, el API retorna un Json estructurado como aparece en la sección de [Contratos](#contratos)

### HTTP Request

`PUT /contracts/v1`

<aside class="success">
Recuerda — En el <a href="https://app.stg.keynua.com/developers/" target=”_blank”>módulo de desarrollo</a> del portal Keynua puedes encontrar la sección <code>Crear contrato en modo desarrollo</code> e iniciar el modo para generar los <code>payloads</code> del api mediante la UI
</aside>

<aside class="notice">
Para adjuntar <a href="#campos-personalizados">campos personalizados</a> a un firmante, copia el JSON desde <a href="https://app.stg.keynua.com/profile/organization/custom-fields" target="_blank">Organización → Campos personalizados</a> con <code>Copiar para API</code> y pégalo en <code>users[].customFieldsInfo</code>. <strong>Solo completa cada <code>value</code></strong>: el <code>id</code>, el <code>name</code>, las claves y cada <code>label</code> ya vienen listos.
</aside>

<aside class="notice">
Para clasificar el contrato, envía <code>labelIds</code> con los ids copiados desde <a href="https://app.stg.keynua.com/profile/organization/labels" target="_blank">Organización → Etiquetas</a>. El detalle está en <a href="#etiquetas">Etiquetas</a>.
</aside>

### Headers

Key | Value
--------- | -----------
x-api-key | your-api-key
authorization | your-api-token
Content-Type | application/json

### Body

Para crear el contrato, se tiene que enviar la data como un solo objeto JSON

Atributo | Tipo | Descripción
--------- | ----------- | -----------
title | string | Título del contrato
description | string | `optional` Descripción del contrato
reference | string | `optional` Referencia del contrato. Este campo es usado como clave de búsqueda en la plataforma web de Keynua
language | string |  `Default "es"` Idioma del contrato. Puede ser `en` o `es`
userEmailNotifications | boolean | `Default "false"` Indica si los usuarios serán notificados por email cuando hay un error o finaliza un contrato
expirationInHours | integer | `optional` Expiración del contrato en horas, a partir de la fecha de inicio del contrato. Mínimo uno (1)
expirationDatetime | string | `optional` Fecha y hora de expiración del contrato en UTC y formato ISO 8601. Ejemplo: `2021-06-17T19:53:58.551Z`.
templateId | string | Id del template a usar. Puedes usar uno de los template públicos de Keynua como `keynua-peru-default`. Si es un proceso customizado, el equipo de Keynua te enviará este valor
onBehalfOf | string | AccountId de una cuenta hija. Este campo es usado para organizaciones que necesitan crear contratos como si fueran sus cuentas hijas. Solo funciona si la cuenta hija pertenece a la misma organización de la cuenta padre y si cuenta con el permiso para crear contratos. Los accountId de las cuentas asociadas se pueden obtener [aquí](https://app.keynua.com/profile/organization/?tab=members), ya sea descargando todos los usuarios o copiando los Id que necesites.
documents | array | Arreglo de los documentos PDFs encodificados en base64 que van a ser firmados. Mínimo 1 y máximo 10. El peso máximo en total no debe ser mayor a 4.5 MB. En lugar de `base64` también se puede enviar `storageId`, como por ejemplo se obtiene de [este](#generar-documentos-rellenados) API.
users | array | Arreglo de los usuarios que firmarán el contrato. El email es opcional y el valor a enviar en **groups** depende del templateId a usar. Para el caso de `keynua-peru-default`, el valor en groups debe ser `signers`. Si utilizan un template customizado en el que hay más de un grupo, por ejemplo firmas con DNI + Firma múltiple, el valor del grupo representará al grupo que pertenece dicho usuario. Puedes ver el detalle de las configuraciones posibles en la sección [Usuarios del contrato](#usuarios-del-contrato)
metadata | object | `optional` Metadata del contrato. Puedes enviar información en este campo como key-value para poder identificar el contrato creado por Keynua con algún Identificador interno de tu sistema.
flags | object | `optional` Se podrá enviar información adicional para crear un contrato. Por ejemplo para configurar un canal de comunicación o enviar la información de [Cavali](#cavali). Para crear un contrato con Pagaré Electrónico, se enviará el key `cavaliData`. Puedes ver el detalle de las configuraciones posibles en la sección [Flags del contrato](#flags-del-contrato)
templateOptions | object | `optional` [Configuración dinámica del template](#configuracion-dinamica-del-template) del contrato, si mandas este campo se omite el templateId
labelIds | array | `optional` Ids de [etiquetas](#etiquetas) activas de la organización. El campo es un arreglo para poder aceptar más adelante; hoy solo se acepta un id. Si se omite o se envía vacío, el contrato queda sin etiqueta. Dos ids responden `InvalidInput`.

### Flags del contrato

Atributo | Tipo | Descripción
--------- | ----------- | -----------
chosenNotificationOptions | stringArray | Se deben enviar los tipos de notificación como string. Los valores pueden ser `sms`, `whatsapp` o `email`. **No se puede enviar sms y whatsapp al mismo tiempo**
livenessLightChallenge | boolean | `optional` Activa (`true`) o desactiva (`false`) el reto de luces en la prueba de vida 3D del contrato. El valor enviado tiene prioridad sobre la configuración de la organización; si no se envía, se usa la configuración de la organización. Solo tiene efecto en flujos que incluyen prueba de vida (liveness)
idDocumentIntegrity | boolean | `optional` Activa (`true`) o desactiva (`false`) la [integridad del documento de identidad](#integridad-del-documento-de-identidad). El valor enviado prevalece sobre el flag del template; si ninguno está definido, se hereda la configuración de la organización. Una configuración específica del item o grupo tiene prioridad sobre este flag. No habilita la captura documental por sí solo.

Ejemplo parcial del body de [creación de un contrato](#crear-un-contrato). Debe combinarse con los demás campos requeridos y un template que incluya captura documental compatible:

```json
{
  "flags": {
    "idDocumentIntegrity": true
  }
}
```

### Usuarios del contrato

Atributo | Tipo | Descripción
--------- | ----------- | -----------
name | string | El nombre del usuario
email | string | El correo electrónico del usuario
phone | string | El teléfono del usuario
groups | array | Nombre de los grupos a los que pertenece el usuario, normalmente siempre pertenece a un sólo grupo. El identificador del grupo será asignado por el equipo de Keynua
validationsToSkip | array | La lista de validaciones que se deben omitir en el flujo de firma. Los valores permitidos en la lista son: `"expiration-date"` (Omitir validación de fecha de expiración), `"instructions-grade"` (Omitir validación de iletrados).
customFieldsInfo | object | `optional` [Campos personalizados](#campos-personalizados) del firmante. Copia el objeto desde el portal con `Copiar para API` y **completa solo cada `value`** (`id`, `name`, claves y `label` ya vienen listos).

## Grupos e items precargados

```json
{
	"users": [
		{
			"groups": ["firmantes-precargados"],
			"prefilledItems": [
				{
					"target": "documentNumber",
					"value": {
						"text": "444332323"
					}
				}
			],
			"name": "Manuel Silva",
			"email": "msilva@keynua.com"
		},
		{
			"groups": ["firmantes-especiales"],
			"prefilledItems": [
				{
					"target": "role",
					"value": {
						"text": "Cliente"
					}
				}
			],
			"name": "Juan Araujo",
			"email": "jaraujo@keynua.com",
		}
	]
}
```

Para conocer qué datos precargados y grupos de usuarios se pueden usar al crear un contrato, dirígete a la sección [Developers](https://app.stg.keynua.com/developers/).

<aside class="warning">Si has usado la opción de Configuración dinámica del template, puedes saltar este paso ya que el target siempre será "documentNumber"</aside>

En la sección `Grupos e items precargados`, elige un template para ver esta información en formato `JSON`. Un ejemplo de la respuesta puede ser la siguiente:

![Image](https://user-images.githubusercontent.com/70590419/201201683-573f0137-a2c9-42a4-acde-47c503505124.png)

A la derecha se puede ver cómo corresponde esta respuesta a la información que se debe enviar al crear el contrato.

Algunas observaciones importantes:

* `id` corresponde al nombre al id del grupo, se incluye dentro del arreglo `groups`.
* `target` corresponde al id del valor precargado, se incluye en `target`, dentro del arreglo `prefilledItems`.
* `values` corresponde a los valores admitidos dentro de un valor precargado. Se debe escoger *un solo valor* de esta lista. Debe ir dentro de `text`.
* De no existir `values`, se puede incluir dentro de `text` cualquier valor (relacionado al dato que se desee precargar).

<aside class="success">
Recuerda — En el <a href="https://app.stg.keynua.com/developers/" target=”_blank”>módulo de desarrollo</a> del portal Keynua puedes encontrar la sección <code>Crear contrato en modo desarrollo</code> e iniciar el modo para generar los <code>payloads</code> del api mediante la UI
</aside>

## Obtener un Contrato

```ruby
require 'uri'
require 'net/http'
require 'openssl'

url = URI("https://api.stg.keynua.com/contracts/v1/{contractId}")

http = Net::HTTP.new(url.host, url.port)
http.use_ssl = true
http.verify_mode = OpenSSL::SSL::VERIFY_NONE

request = Net::HTTP::Get.new(url)
request["x-api-key"] = 'YOUR-API-KEY-HERE'
request["authorization"] = 'YOUR-API-TOKEN-HERE'

response = http.request(request)
puts response.read_body
```

```python
import http.client

conn = http.client.HTTPSConnection("api.stg.keynua.com")

headers = {
    'x-api-key': "YOUR-API-KEY-HERE",
    'authorization': "YOUR-API-TOKEN-HERE"
    }

conn.request("GET", "/contracts/v1/{contractId}", "", headers)

res = conn.getresponse()
data = res.read()

print(data.decode("utf-8"))
```

```shell
curl --request GET \
  --url 'https://api.stg.keynua.com/contracts/v1/{contractId}' \
  --header 'x-api-key: YOUR-API-KEY-HERE' \
  --header 'authorization: YOUR-API-TOKEN-HERE' \
```

```javascript
const http = require("https");

const options = {
  "method": "GET",
  "hostname": "api.stg.keynua.com",
  "path": "/contracts/v1/{contractId}",
  "headers": {
    "x-api-key": "YOUR-API-KEY-HERE",
    "authorization": "YOUR-API-TOKEN-HERE"
  }
};

const req = http.request(options, function (res) {
  const chunks = [];

  res.on("data", function (chunk) {
    chunks.push(chunk);
  });

  res.on("end", function () {
    const body = Buffer.concat(chunks);
    console.log(body.toString());
  });
});

req.end();
```

> Si el contrato fue obtenido satisfactoriamente, el API retorna un Json estructurado como aparece en la sección de [Contratos](#contratos)

Este API obtiene un contrato específico. Si un firmante tenía [campos personalizados](#campos-personalizados) al crear el contrato, `users[].customFieldsInfo` trae el snapshot guardado (`id`, `name`, `fields`). Si el contrato tiene [etiquetas](#etiquetas), `labels` trae el snapshot `{ id, name, color }`. Si no tiene, el campo no aparece.

### HTTP Request

`GET /contracts/v1/{contractId}`

### URL Parameters

Parámetro | Descripción
--------- | -----------
contractId | El ID del Contrato a obtener

### Query Parameters

Parámetro | Tipo | Descripción
--------- | ----------- | -----------
startAt | integer | Índice desde el cual se desea iniciar la paginación de los items. Este parámetro es opcional. El valor por defecto es `0`
limit | integer | Cantidad máxima de elementos a devolver en la consulta. Este parámetro es opcional. El valor por defecto es `50`
values | boolean | Indica si se quiere obtener los valores de los items. Este parámetro es opcional. El valor por defecto es `true`

## Eliminar un Contrato

```ruby
require 'uri'
require 'net/http'
require 'openssl'

url = URI("https://api.stg.keynua.com/contracts/v1/{contractId}")

http = Net::HTTP.new(url.host, url.port)
http.use_ssl = true
http.verify_mode = OpenSSL::SSL::VERIFY_NONE

request = Net::HTTP::Delete.new(url)
request["authorization"] =
request["x-api-key"] = 'YOUR-API-KEY-HERE'
request["authorization"] = 'YOUR-API-TOKEN-HERE'

response = http.request(request)
puts response.read_body
```

```python
import http.client

conn = http.client.HTTPSConnection("api.stg.keynua.com")

headers = {
    'x-api-key': "YOUR-API-KEY-HERE",
    'authorization': "YOUR-API-TOKEN-HERE"
    }

conn.request("DELETE", "/contracts/v1/{contractId}", "", headers)

res = conn.getresponse()
data = res.read()

print(data.decode("utf-8"))
```

```shell
curl --request DELETE \
  --url https://api.stg.keynua.com/contracts/v1/{contractId} \
  --header 'x-api-key: YOUR-API-KEY-HERE' \
  --header 'authorization: YOUR-API-TOKEN-HERE' \
```

```javascript
const https = require("https");

const options = {
  method: "DELETE",
  hostname: "api.stg.keynua.com",
  path: "/contracts/v1/{contractId}",
  headers: {
    "x-api-key": "YOUR-API-KEY-HERE",
    "authorization": "YOUR-API-TOKEN-HERE"
  }
};

const req = https.request(options, function (res) {
  const chunks = [];

  res.on("data", function (chunk) {
    chunks.push(chunk);
  });

  res.on("end", function () {
    const body = Buffer.concat(chunks);
    console.log(body.toString());
  });
});

req.end();
```

> Si el contrato fue eliminado, el API retornará un JSON como el siguiente:

```json
{
  "deletedAt": "2026-05-05T19:00:00.000Z"
}
```

> Si además se borraron los documentos del contrato, el API retornará:

```json
{
  "deletedAt": "2026-05-05T19:00:00.000Z",
  "documentsDeletedAt": "2026-05-05T19:00:01.000Z",
  "deletedKeysCount": 12
}
```

> Si el contrato fue eliminado pero el borrado de documentos falló, el API retornará:

```json
{
  "deletedAt": "2026-05-05T19:00:00.000Z",
  "documentsDeletionError": "SomeErrorCode"
}
```

Este API elimina un Contrato. La eliminación es lógica, es decir, el contrato queda marcado como eliminado. Opcionalmente, también puede borrar permanentemente los documentos asociados al contrato y sus archivos derivados en S3.

### HTTP Request

`DELETE /contracts/v1/{contractId}`

### URL Parameters

Parámetro | Descripción
--------- | -----------
contractId | El ID del Contrato a eliminar

### Query Parameters

Parámetro | Tipo | Descripción
--------- | ----------- | -----------
deleteDocuments | boolean | Opcional. Si es `true`, además de eliminar el contrato, el API intenta borrar los documentos y archivos derivados del contrato en S3. El valor por defecto es `false`.

<aside class="warning">No se puede eliminar un contrato que su estado es <code>done</code>. Si eliminas un contrato que aún no ha sido iniciado por el firmante, la transacción utilizada será reintegrada a tu saldo. Si el contrato ya fue iniciado por el firmante, se tomará como una transacción utilizada.</aside>

<aside class="notice">Cuando se usa <code>deleteDocuments=true</code>, si la eliminación lógica del contrato fue exitosa pero el borrado de documentos falló, la respuesta incluirá <code>documentsDeletionError</code>. En ese caso puedes reintentar el borrado con <a href="#eliminar-documentos-de-un-contrato">POST /contracts/v1/{contractId}/delete-documents</a>.</aside>

## Eliminar documentos de un Contrato

```ruby
require 'uri'
require 'net/http'
require 'openssl'

url = URI("https://api.stg.keynua.com/contracts/v1/{contractId}/delete-documents")

http = Net::HTTP.new(url.host, url.port)
http.use_ssl = true
http.verify_mode = OpenSSL::SSL::VERIFY_NONE

request = Net::HTTP::Post.new(url)
request["x-api-key"] = 'YOUR-API-KEY-HERE'
request["authorization"] = 'YOUR-API-TOKEN-HERE'
request["content-type"] = 'application/json'
request.body = "{}"

response = http.request(request)
puts response.read_body
```

```python
import http.client

conn = http.client.HTTPSConnection("api.stg.keynua.com")

payload = "{}"

headers = {
    'x-api-key': "YOUR-API-KEY-HERE",
    'authorization': "YOUR-API-TOKEN-HERE",
    'content-type': "application/json"
    }

conn.request("POST", "/contracts/v1/{contractId}/delete-documents", payload, headers)

res = conn.getresponse()
data = res.read()

print(data.decode("utf-8"))
```

```shell
curl --request POST \
  --url https://api.stg.keynua.com/contracts/v1/{contractId}/delete-documents \
  --header 'x-api-key: YOUR-API-KEY-HERE' \
  --header 'authorization: YOUR-API-TOKEN-HERE' \
  --header 'content-type: application/json' \
  --data '{}'
```

```javascript
const https = require("https");

const options = {
  method: "POST",
  hostname: "api.stg.keynua.com",
  path: "/contracts/v1/{contractId}/delete-documents",
  headers: {
    "x-api-key": "YOUR-API-KEY-HERE",
    "authorization": "YOUR-API-TOKEN-HERE",
    "content-type": "application/json"
  }
};

const req = https.request(options, function (res) {
  const chunks = [];

  res.on("data", function (chunk) {
    chunks.push(chunk);
  });

  res.on("end", function () {
    const body = Buffer.concat(chunks);
    console.log(body.toString());
  });
});

req.write("{}");
req.end();
```

> Si los documentos del contrato fueron eliminados, el API retornará un JSON como el siguiente:

```json
{
  "contractId": "contract-id",
  "documentsDeletedAt": "2026-05-05T19:00:00.000Z",
  "deletedKeysCount": 12
}
```

Este API borra permanentemente los documentos de un Contrato y sus archivos derivados en S3. Antes del borrado, guarda una copia inmutable para auditoría y verificación.

Es útil para borrar los documentos sin volver a eliminar el contrato, o para reintentar el borrado cuando falló al invocar [`DELETE /contracts/v1/{contractId}?deleteDocuments=true`](#eliminar-un-contrato).

### HTTP Request

`POST /contracts/v1/{contractId}/delete-documents`

### URL Parameters

Parámetro | Descripción
--------- | -----------
contractId | El ID del Contrato cuyos documentos se desean eliminar

<aside class="warning">Este API solo puede usarse si el contrato está eliminado o finalizado. Además, esta operación es <strong>permanente</strong> sobre los archivos en S3 y no se puede deshacer. El token utilizado debe pertenecer al dueño del contrato o a la organización dueña del contrato.</aside>

# Aprobación de un Contrato

Este API Aprueba un Contrato, solo retornará un resultado exitoso si el contrato se encuentra en el estado: `contract_approval`. Este estado se asigna cuando el item de tipo `contractapproval` se pone en `working`. Para obtener el evento que asigna el estado puede integrar el webhook `ItemWorking` y validar que el atributo `type` sea igual al mencionado.

## Aprobar un Contrato

```ruby
require 'uri'
require 'net/http'
require 'openssl'

url = URI("https://api.stg.keynua.com/contracts/v1/approve-contract")

http = Net::HTTP.new(url.host, url.port)
http.use_ssl = true
http.verify_mode = OpenSSL::SSL::VERIFY_NONE

request = Net::HTTP::Post.new(url)
request["x-api-key"] = 'YOUR-API-KEY-HERE'
request["authorization"] = 'YOUR-API-TOKEN-HERE'
request["content-type"] = 'application/json'
request.body = "{\n  \"contractId\": \"CONTRACT-ID\",\n  \"message\": \"Crédito aprobado\"}\n"

response = http.request(request)
puts response.read_body
```

```python
import http.client

conn = http.client.HTTPSConnection("api.stg.keynua.com")

payload = "{\n  \"contractId\": \"CONTRACT-ID\",\n  \"message\": \"Crédito aprobado\"}\n"


headers = {
    'x-api-key': "YOUR-API-KEY-HERE",
    'authorization': "YOUR-API-TOKEN-HERE"
    'content-type': "application/json"
    }

conn.request("POST", "/contracts/v1/approve-contract", payload, headers)

res = conn.getresponse()
data = res.read()

print(data.decode("utf-8"))
```

```shell
curl --request DELETE \
  --url https://api.stg.keynua.com/contracts/v1/approve-contract \
  --header 'x-api-key: YOUR-API-KEY-HERE' \
  --header 'authorization: YOUR-API-TOKEN-HERE' \
  --header 'content-type: application/json' \
  --data '{
  "contractId": "CONTRACT-ID",
  "message": "Crédito aprobado",
}'
```

```javascript
const https = require("https");

const data = JSON.stringify({
  contractId: 'CONTRACT-ID',
  message: 'Crédito aprobado',
});

const options = {
  method: "POST",
  hostname: "api.stg.keynua.com",
  path: "/contracts/v1/approve-contract",
  headers: {
    "x-api-key": "YOUR-API-KEY-HERE",
    "authorization": "YOUR-API-TOKEN-HERE"
    "content-type": "application/json",
    "content-length": data.length
  }
};

const req = https.request(options, function (res) {
  const chunks = [];

  res.on("data", function (chunk) {
    chunks.push(chunk);
  });

  res.on("end", function () {
    const body = Buffer.concat(chunks);
    console.log(body.toString());
  });
});

req.on('error', (error) => {
  console.error(error)
});

req.write(data);
req.end();
```

> Si el contrato fue aprobado, el API retornará un JSON como el siguiente:

```json
{
  "success": true,
  "item": {
	"itemId": 1,
	"itemState": "s",
	"itemVersion": 1
  }
}
```

### HTTP Request

`POST /contracts/v1/approve-contract`

### Body

Parámetro | Descripción
--------- | -----------
contractId | El ID del Contrato a eliminar
message | Motivo de aprobación

## Declinar un Contrato

```ruby
require 'uri'
require 'net/http'
require 'openssl'

url = URI("https://api.stg.keynua.com/contracts/v1/decline-contract")

http = Net::HTTP.new(url.host, url.port)
http.use_ssl = true
http.verify_mode = OpenSSL::SSL::VERIFY_NONE

request = Net::HTTP::Post.new(url)
request["x-api-key"] = 'YOUR-API-KEY-HERE'
request["authorization"] = 'YOUR-API-TOKEN-HERE'
request["content-type"] = 'application/json'
request.body = "{\n  \"contractId\": \"CONTRACT-ID\",\n  \"message\": \"Crédito declinado\"}\n"

response = http.request(request)
puts response.read_body
```

```python
import http.client

conn = http.client.HTTPSConnection("api.stg.keynua.com")

payload = "{\n  \"contractId\": \"CONTRACT-ID\",\n  \"message\": \"Crédito declinado\"}\n"


headers = {
    'x-api-key': "YOUR-API-KEY-HERE",
    'authorization': "YOUR-API-TOKEN-HERE"
    'content-type': "application/json"
    }

conn.request("POST", "/contracts/v1/decline-contract", payload, headers)

res = conn.getresponse()
data = res.read()

print(data.decode("utf-8"))
```

```shell
curl --request DELETE \
  --url https://api.stg.keynua.com/contracts/v1/decline-contract \
  --header 'x-api-key: YOUR-API-KEY-HERE' \
  --header 'authorization: YOUR-API-TOKEN-HERE' \
  --header 'content-type: application/json' \
  --data '{
  "contractId": "CONTRACT-ID",
  "message": "Crédito declinado",
}'
```

```javascript
const https = require("https");

const data = JSON.stringify({
  contractId: 'CONTRACT-ID',
  message: 'Crédito declinado',
});

const options = {
  method: "POST",
  hostname: "api.stg.keynua.com",
  path: "/contracts/v1/decline-contract",
  headers: {
    "x-api-key": "YOUR-API-KEY-HERE",
    "authorization": "YOUR-API-TOKEN-HERE"
    "content-type": "application/json",
    "content-length": data.length
  }
};

const req = https.request(options, function (res) {
  const chunks = [];

  res.on("data", function (chunk) {
    chunks.push(chunk);
  });

  res.on("end", function () {
    const body = Buffer.concat(chunks);
    console.log(body.toString());
  });
});

req.on('error', (error) => {
  console.error(error)
});

req.write(data);
req.end();
```

> Si el contrato fue aprobado, el API retornará un JSON como el siguiente:

```json
{
  "success": true,
  "item": {
	"itemId": 1,
	"itemState": "e",
	"itemVersion": 1
  }
}
```

### HTTP Request

`POST /contracts/v1/decline-contract`

### Body

Parámetro | Descripción
--------- | -----------
contractId | El ID del Contrato a eliminar
message | Motivo de declinación

# Items del Contrato
Para llevar a cabo el flujo de firma de un contrato, cada uno de los usuarios deberá ingresar la información necesaria para firmar. Por ejemplo: la foto de su DNI, el video diciendo el código corto o el número de su DNI. También hace referencia a los procesos internos llevados a cabo por Keynua, por ejemplo la generación del PDF final o validación biométrica. A cada uno de estos elementos los llamamos **Item**
## Actualizar datos Cavali de un Contrato

```ruby
require 'uri'
require 'net/http'
require 'openssl'

url = URI("https://api.stg.keynua.com/contracts/v1/cavali-data")

http = Net::HTTP.new(url.host, url.port)
http.use_ssl = true
http.verify_mode = OpenSSL::SSL::VERIFY_NONE

request = Net::HTTP::Put.new(url)
request["x-api-key"] = 'YOUR-API-KEY-HERE'
request["authorization"] = 'YOUR-API-TOKEN-HERE'
request["content-type"] = 'application/json'
request.body = "{\n  \"contractId\": \"CONTRACT-ID\",\n  \"cavali\": {\n    \"uniqueCode\": \"000127\",\n    \"creditNumber\": \"CR-000127\"\n  }\n}"

response = http.request(request)
puts response.read_body
```

```python
import http.client

conn = http.client.HTTPSConnection("api.stg.keynua.com")

payload = "{\n  \"contractId\": \"CONTRACT-ID\",\n  \"cavali\": {\n    \"uniqueCode\": \"000127\",\n    \"creditNumber\": \"CR-000127\"\n  }\n}"

headers = {
    'x-api-key': "YOUR-API-KEY-HERE",
    'authorization': "YOUR-API-TOKEN-HERE",
    'content-type': "application/json"
    }

conn.request("PUT", "/contracts/v1/cavali-data", payload, headers)

res = conn.getresponse()
data = res.read()

print(data.decode("utf-8"))
```

```shell
curl --request PUT \
  --url https://api.stg.keynua.com/contracts/v1/cavali-data \
  --header 'x-api-key: YOUR-API-KEY-HERE' \
  --header 'authorization: YOUR-API-TOKEN-HERE' \
  --header 'content-type: application/json' \
  --data '{
  "contractId": "CONTRACT-ID",
  "cavali": {
    "uniqueCode": "000127",
    "creditNumber": "CR-000127"
  }
}'
```

```javascript
const https = require("https");

const data = JSON.stringify({
  contractId: 'CONTRACT-ID',
  cavali: {
    uniqueCode: '000127',
    creditNumber: 'CR-000127',
  },
});

const options = {
  method: "PUT",
  hostname: "api.stg.keynua.com",
  path: "/contracts/v1/cavali-data",
  headers: {
    "x-api-key": "YOUR-API-KEY-HERE",
    "authorization": "YOUR-API-TOKEN-HERE",
    "content-type": "application/json",
    "content-length": data.length
  }
};

const req = https.request(options, function (res) {
  const chunks = [];

  res.on("data", function (chunk) {
    chunks.push(chunk);
  });

  res.on("end", function () {
    const body = Buffer.concat(chunks);
    console.log(body.toString());
  });
});

req.on('error', (error) => {
  console.error(error)
});

req.write(data);
req.end();
```

> Si los datos fueron actualizados, el API retornará `200` con un JSON vacío:

```json
{}
```

Permite cambiar el `uniqueCode` y el `creditNumber` del Pagaré de un contrato ya creado, sin recrearlo, mientras el contrato no haya finalizado (también después de que algún participante haya firmado). El resto de `cavaliData` no se puede modificar por este método.

### HTTP Request

`PUT /contracts/v1/cavali-data`

### Body

Parámetro | Descripción
--------- | -----------
contractId | El ID del Contrato
cavali | Objeto con `uniqueCode` y/o `creditNumber` (mismas reglas que en [Cavali](#cavali))

### Errores

Code | HTTP | Descripción
--------- | ----------- | -----------
InvalidState | 400 | El contrato ya finalizó o fue eliminado
InvalidContract | 400 | El contrato no tiene `cavaliData`
Forbidden | 403 | El token no tiene permiso sobre ese contrato
NotFound | 404 | El contrato no existe

## Propiedades de un Item

```json
{
	"id": 4,
	"version": 1,
	"state": "success",
	"userId": null,
	"reference": "pdf",
	"title": "Certificado y documentos",
	"type": "pdf",
	"stageIndex": 1,
	"value": {
		"url": "signed-url"
	}
}
```

Atributo | Tipo | Descripción
--------- | ----------- | -----------
id | integer | Identificador del item
version | integer | Versión del item. Siempre se mostrará la última versión disponible
state | string | El estado del item. Puede tener los siguientes valores: `success`, `pending`, `working`, `error`
userId | integer | El identificador del usuario al que está relacionado este item
reference | string | La referencia del item (está relacionado con la plantilla del contrato)
title | string | Un título referente al item
type | string | El ID del [tipo del Item](#tipos-de-item) al que pertenece
stageIndex | integer | El índice del nivel al que pertenece el item
value | object | El [valor del item](#valores-por-tipo-de-item). La estructura varía de acuerdo al tipo del item. Cuando se trata de un Item que contiene un Archivo, habrá un key **url** el cual contiene la URL firmada para poder descargar el archivo. **Las URLs firmadas tienen una duración máxima de 12 horas**. Cuando el item tenga estado Error, se obtendrá el siguiente detalle de [error por tipo de Item](#errores-por-tipo-de-item)

## Tipos de Item
En la siguiente tabla podrás ver los Tipos de Items que existen en Keynua. Los Items **"User Input"** se refieren a los Items que deben ser enviados por los usuarios.

Item | Id | User Input | Descripción
--------- | ----------- | ----------- | -----------
Términos y condiciones | terms | `si` | Hace  referencia a si el usuario ha aceptado o no los términos y condiciones
Verificación de documentos | documents | `si` | Indica que se le han mostrado los documentos a firmar al usuario
Campo de Texto | text | `si` | Campo de texto ingresado por el usuario o por el creador del contrato, por ejemplo el número de Documento de Identidad
Imagen | image | `si` | Hace referencia a una imagen subida por un usuario, por ejemplo, foto del documento de identidad
Firma Ológrafa | imagesign | `si` | Firma ológrafa realizada por el usuario en el proceso de firma
Video | video | `si` | Video realizado por el usuario, en la mayoría de los casos hace referencia a la videofirma.
Email | email | `no` | Hace referencia al envío del email a un usuario
Reconocimiento de Documento | detectlabels | `no` | Proceso de Reconocimiento del formato de un Documento. Por ejemplo, si se le pide subir a un usuario la foto de su DNI del país y sube la foto de su pasaporte, este proceso detectará que no es el documento solicitado y arrojará un error
Reconocimiento de textos | checklabels | `no` | Este proceso realiza la verificación de textos entre 2 elementos, por ejemplo la búsqueda del documento de identidad ingresado y los textos extraídos de la imagen del documento
Conversión de Video | convertvideo | `no` | Proceso que indica que el video del firmante tiene un formato correcto para ser procesado
Reniec | reniec | `no` | Proceso que indica el resultado de la búsqueda del DNI ingresado en Reniec
Validación de Biometría Facial | facematch | `no` | Proceso que indica la validación Biométrica entre 2 elementos que pueden ser por ejemplo la foto obtenida de RENIEC y la videofirma realizada por el usuario
Reconocimiento de texto hablado | transcribe | `no` | Indica si el usuario dijo como texto hablado el código que corresponde con los documentos que está firmando
Prueba de vida | livenessdetection | `no` | Indica si se detectó vida en el video del usuario
Aprobación Manual| manualapproval | `no` | Indica si hubo una aprobación manual de algún Item como `detectlabels`, `facematch` o `transcribe`
Generación de imágenes para insertar en el PDF final | generatethumbnails | `no` | Proceso que indica si se pudieron obtener los thumbnails necesarios antes de  poder crear el PDF de documento de firma final (Certificado)
Documento de Firma Electrónica/Digital | pdf | `no` | Indica si el archivo PDF de la firma electrónica se generó satisfactoriamente. **En este Item puedes encontrar el PDF final de firma electrónica generado por Keynua**
Firma Digital | dsignature | `no` | Proceso de firma digital aplicado a un archivo de firma electrónica. En este Item puedes encontrar el archivo digital, en caso de que tu proceso incluya firma digital
Cavali - Perú | cavali | `no` | Proceso que indica el registro de un Pagaré electrónico en Cavali para Perú
Blockchain | blockchain | `no` | Proceso que indica si se registró correctamente el hash del documento de firma electrónica final(certificado) en Blockchain
Normativa NOM151 - México | knom151 | `no` | Proceso que indica si se generó correctamente la constancia de conservación según la norma Méxicana NOM151
Firma Múltiple | bulksignature | `no` | Indica si se solicitó firmar al usuario de firma múltiple o si firmó satsifactoriamente. El estado "error" no está implementado por el momento en este Item.
Aprobación de contrato | contractapproval | `no` | Solicita aprobación por parte del administrador para finalizar el contrato.
Formulario de plantilla de documento | documenttemplateform | `sí` | Solicita completar un formulario que contiene los campos agregados a la plantilla de documento.
Validación de cuestionario | questionnairecheck | `sí` | Valida las respuestas ingresadas por el usuario en el cuestionario.

## Valores por tipo de item

En las siguientes tablas podrás ver los campos que se retornan en `value` de cada item.

### Formulario de plantilla de documento

```json
{
  "fields": [
    {
      "id": "number-y2ga911c4cdas",
      "value": "123123123"
    },
    {
      "id": "names-ubxx8pjp9a3m",
      "value": "test"
    }
  ]
}
```

Type: `documenttemplateform`

Atributo | Tipo | Opcional | Descripción
--------- | ----------- | ----------- | -----------
fields | array | no | Arreglo de campos
fields[].id | string | no | Id del campo
fields[].value | string | no | Valor del campo

### Cuestionario

```json
{
  "questions": [
    {
      "options": [
        "De 0 a 6 meses",
        "De 6 meses a un año",
        "De un año a 3 años",
        "Más de 3 años"
      ],
      "id": "tiempo",
      "question": "¿Cuánto tiempo vive usted en la vivienda declarada?",
      "type": "radio",
      "required": true,
      "value": "De 0 a 6 meses"
    },
    {
      "id": "referencias",
      "question": "Referencias",
      "type": "string",
      "required": true,
      "value": "testing"
    }
  ]
}
```

Type: `questionnairecheck`

Atributo | Tipo | Opcional | Descripción
--------- | ----------- | ----------- | -----------
questions | array | no | Arreglo de preguntas
questions[].id | string | no | Id de la pregunta
questions[].options | string[] | sí | Si `type` es `checkbox` o `radio`, opciones de respuesta
questions[].question | string | no | Pregunta hecha al usuario
questions[].type | `checkbox`, `radio`, `string`, `email`, `number`, `date` | no | Tipo de pregunta
questions[].required | boolean | no | Si responder la pregunta es obligatorio
questions[].placeholder | string | sí | Sugerencia de respuesta
questions[].minLength | number | sí | Si `type` es `string`, mínima cantidad de caracteres aceptados
questions[].maxLength | number | sí | Si `type` es `string`, máxima cantidad de caracteres aceptados
questions[].max | number | sí | Si `type` es `number`, máximo valor aceptado
questions[].min | number | sí | Si `type` es `number`, mínimo valor aceptado
questions[].value | string | no | Valor de la respuesta

### Documento PDF final

```json
{
  "url": "https://cmfiles.keynua.com/contracts/...",
  "individualDocsUrls": [
    "https://cmfiles.keynua.com/contracts/...",
    "https://cmfiles.keynua.com/contracts/..."
  ],
  "individualDocs": [
    {
      "hash": "92cc7ac31e511ef740fd7804c58b2d5f8602b467779598793210e69fda5ffe07",
      "userIds": [
        0
      ]
    }
  ],
  "userGroupDocs": [
    {
      "hash": "92cc7ac31e511ef740fd7804c58b2d5f8602b467779598793210e69fda5ffe07",
      "userIds": [
        0
      ],
      "url": "https://cmfiles.keynua.com/contracts/..."
    }
  ]
}
```

Type: `pdf`

Atributo | Tipo | Opcional | Descripción
--------- | ----------- | ----------- | -----------
url | string | no | Url del documento PDF firmado **Expira en 12 horas**
individualDocsUrls | string[] | sí | Urls por cada documento PDF agregado al contrato
individualDocs[] | array | sí | Documentos por cada grupo de firmantes (si aplica) o por cada documento del contrato
individualDocsUrls[].hash | string | no | SHA256 del documento firmado
individualDocsUrls[].userIds | string[] | no | Ids de los firmantes del documento
userGroupDocs[] | array | sí | Documentos por cada grupo de firmantes
userGroupDocs[].hash | string | no | SHA256 del documento firmado
userGroupDocs[].userIds | string[] | no | Ids de los firmantes del documento
userGroupDocs[].url | string | no | Url del documento firmado solo por los integrantes del grupo **Expira en 12 horas**

### Imagen

```json
{
  "original": {
    "url": "https://cmfiles.keynua.com/cont..."
  }
}
```

Type: `image`

Atributo | Tipo | Opcional | Descripción
--------- | ----------- | ----------- | -----------
original | string | no | Url de la imagen **Expira en 12 horas**
location | [GeolocationPosition](https://developer.mozilla.org/en-US/docs/Web/API/GeolocationPosition) | sí | Contiene información sobre la posición GPS de la imagen
address | string | sí | Dirección calculada a partir de la posición

### Conversión de video

```json
{
  "success": true
}
```

Type: `convertvideo`

Atributo | Tipo | Opcional | Descripción
--------- | ----------- | ----------- | -----------
success | boolean | no | Si la conversión del video fue exitosa.

### OCR y Prueba de vida 3D

```json
{
  "auditTrail":"https://cmfiles.keynua.com/...",
  "idScanFrontImage": "https://cmfiles.keynua.com/...",
  "idScanBackImage": "https://cmfiles.keynua.com/...",
  "facematchScore": 99.91,
  "ocrData": {
    "rut": "17840680",
    "birthPlace": "SANTIAGO",
    "familyNames": "JEREZ",
    "names": "ALVARO",
    "nationality": "CHL",
    "sex": "M",
    "digitChecker": "9",
    "type": "cl-id",
    "idNumber": "490862869",
    "issueDate": "2021-11-16",
    "birthDate": "1991-10-04",
    "expirationDate": "2031-10-04"
  }
}
```

Type: `livenessinput`

Atributo | Tipo | Descripción
--------- | ----------- | -----------
auditTrail | string | URL de la imagen del rostro del usuario obtenida en la prueba de vida 3D **Expira en 12 horas**
idScanFrontImage | string | URL de la foto de la parte frontal del documento obtenida en la validación del documento 3D **Expira en 12 horas**
idScanBackImage | string | URL de la foto de la parte trasera del documento obtenida en la validación del documento 3D. La parte trasera no se pide en algunos casos, como en el caso del DNI Peruano **Expira en 12 horas**
facematchScore | number | Porcentaje de validación biométrico entre la prueba de vida 3D y el documento escaneado. Solo tendrá valor si se realizar la prueba de vida 3D y la validación de documento 3D
ocrData | object | Información OCR obtenida del documento. La información varía por país y se detalla en los recuadros de abajo

Un item `livenessinput` puede reunir captura del rostro y del documento. El OCR extrae los datos del documento; el liveness evalúa la prueba de vida; y la [integridad documental](#integridad-del-documento-de-identidad), cuando está activada en un flujo compatible, evalúa posibles alteraciones o el uso de copias. Son validaciones diferentes: completar la captura del rostro no significa que el documento haya sido aprobado.

La respuesta pública de este item no incluye el detalle `documentIntegrity`, sus scores ni `documentIntegrityError`. Para interpretar una validación no aprobada, consulta los [errores de livenessinput](#livenessinput). No confundas el porcentaje `facematchScore`, que corresponde a la comparación facial, con un score de integridad.

DocumentType: `co-id`

Atributo | Tipo | Descripción
--------- | ----------- | -----------
ocrData.type | string | Tipo de documento
ocrData.idNumber | string | Número de documento
ocrData.names | string | Nombre completo
ocrData.familyNames | string | Apellidos
ocrData.birthDate | string | Fecha de nacimiento, formato: MMMM-MM-DD
ocrData.barcode | string | Información de el código de barras del documento

DocumentType: `cl-id`

Atributo | Tipo | Descripción
--------- | ----------- | -----------
ocrData.type | string | Tipo de documento
ocrData.idNumber | string | Número de documento
ocrData.names | string | Nombre completo
ocrData.familyNames | string | Apellidos
ocrData.birthDate | string | Fecha de nacimiento, formato: MMMM-MM-DD
ocrData.birthPlace | string | Lugar de nacimiento
ocrData.expirationDate | string | Fecha de expiración, formato: MMMM-MM-DD
ocrData.issueDate | string | Fecha de expiración, formato: MMMM-MM-DD
ocrData.nationality | string | Nacionalidad
ocrData.rut | string | Número rut
ocrData.digitChecker | string | Dígito verificador
ocrData.sex | string | Los valores posibles son: `F` y `M`

DocumentType: `mx-id`

Atributo | Tipo | Descripción
--------- | ----------- | -----------
ocrData.type | string | Tipo de documento
ocrData.idNumber | string | Número de documento
ocrData.names | string | Nombre completo
ocrData.familyNames | string | Apellidos
ocrData.birthDate | string | Fecha de nacimiento, formato: MMMM-MM-DD
ocrData.expirationDate | string | Fecha de expiración, formato: MMMM-MM-DD
ocrData.issueDate | string | Fecha de expiración, formato: MMMM-MM-DD
ocrData.address | array | Dirección actual
ocrData.sex | string | Los valores posibles son: `F` y `M`
ocrData.voterKey | string | Id del documento

DocumentType: `pe-id`

Atributo | Tipo | Descripción
--------- | ----------- | -----------
ocrData.type | string | Tipo de documento
ocrData.idNumber | string | Número de documento
ocrData.names | string | Nombre completo
ocrData.familyNames | string | Apellidos
ocrData.birthDate | string | Fecha de nacimiento, formato: MMMM-MM-DD
ocrData.expirationDate | string | Fecha de expiración, formato: MMMM-MM-DD
ocrData.issueDate | string | Fecha de expiración, formato: MMMM-MM-DD
ocrData.address | array | Dirección. Solo viene si se escanea la parte trasera del DNI

DocumentType: `pe-ce`

Atributo | Tipo | Descripción
--------- | ----------- | -----------
ocrData.type | string | Tipo de documento
ocrData.idNumber | string | Número de documento
ocrData.names | string | Nombre completo
ocrData.familyNames | string | Apellidos
ocrData.birthDate | string | Fecha de nacimiento, formato: MMMM-MM-DD
ocrData.nationality | string | Nacionalidad, formato: [ISO 3166-1 alpha-3](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-3)
ocrData.sex | string | Los valores posibles son: `F` y `M`

DocumentType: `global`

Atributo | Tipo | Descripción
--------- | ----------- | -----------
ocrData.type | string | Tipo de documento
ocrData.idNumber | string | Número de documento
ocrData.names | string | Nombre completo
ocrData.familyNames | string | Apellidos
ocrData.expirationDate | string | Fecha de expiración, formato: MMMM-MM-DD

### Pagaré Cavali

```json
{
  "success": true,
  "processId": "472406",
  "processMessage": "Proceso ejecutado exitosamente"
}
```

Type: `cavali`

Atributo | Tipo | Opcional | Descripción
--------- | ----------- | ----------- | -----------
success | boolean | no | `true` cuando el Pagaré quedó registrado en CAVALI
processId | string | no | Número de proceso asignado por CAVALI al Pagaré
processMessage | string | si | Mensaje de confirmación de CAVALI

## Errores por tipo de Item

Cuando ocurra un error en un Item, se obtendrán principalmente 2 atributos: `code` y `message`.

> Por ejem:


```json
{
	"code": "NotValidIdCard",
	"message": "El documento de identificación no es válido."
}
```

El valor de `code` depende del tipo de error y tipo de Item como se detalla  a continuación
### documents

Code | Descripción
--------- | -----------
DocumentRejectedBySigner | El usuario rechazó el documento.

<aside class="notice">Para este Item, el valor de <code>message</code> vendría a ser el texto ingresado por la persona que rechazó el documento.</aside>

### reniec

Code | Descripción
--------- | -----------
ReniecFailed | Ha fallado la conexión con Reniec y no fue posible obtener la información.
NotAllowedCancellation | El documento se encuentra cancelado.
NotAllowedRestriction | El documento presenta restricciones por parte de Reniec.
NotAllowedObservation | El documento presenta observaciones por parte de Reniec.
### convertvideo

Code | Descripción
--------- | -----------
ConvertVideoFailed | No ha sido posible procesar el video del firmante. Este error puede ocurrir si el video es inválido.

### detectlabels

Code | Descripción
--------- | -----------
DidNotPass | La imagen procesada no es un documento válido.
DetectLabelsFailed | No ha sido posible detectar el formato esperado ni textos en la imagen.

### checklabels

Code | Descripción
--------- | -----------
unmatchedInputText | El texto ingresado no coincide con la imagen del documento de identificación.
NotValidIdCard | El documento de identificación no es válido.
NotValidExpirationDateInIdCard | La fecha de expiración del documento no es válida.
ExpirationDateNotDetected | No se ha detectado la fecha de expiración en el documento.
NoDetectedTextsInImage | No se pudo detectar ningún texto dentro de la imagen.
DuplicatesFoundInId | Se ha detectado más de un documento de identificación.

### transcribe

Code | Descripción
--------- | -----------
ShortCodeNotFound | Error en el código hablado.
TranscriptionFailed | No fue posible extraer el audio del video.

### facematch

Code | Descripción
--------- | -----------
NotAMatch | La cara del video no coincide con el documento oficial.
SourceFaceNotFound | La cara en la imagen no se pudo encontrar.
FacemasksDetected | Se ha detectado una mascarilla en la imagen.
FaceMatchError | No fue posible encontrar una coincidencia facial.
MarkedAsFraud | Ha sido marcado como un posible fraude por parte de Keynua.

### livenessdetection

Code | Descripción
--------- | -----------
AdminReject | Error obteniendo la prueba de vida del video.
ManyFacesDetected | Han sido detectadas múltiples caras en el video.
ScoreTooLow | El video no ha pasado el score mínimo y debe volver a enviarse.
NoFacesDetected | No se detectó ningún rostro en el video
InvalidPayloadStructure | Error obteniendo la prueba de vida del video.
MarkedAsFraud | Ha sido marcado como un posible fraude por parte de Keynua.

### manualapproval

Code | Descripción
--------- | -----------
ManualApproveRejected | El item ha sido rechazado por el administrador del contrato.

### livenessinput

#### Errores de captura en el navegador

<aside class="notice">La siguiente tabla describe los errores de captura del SDK que se muestran en el navegador. No describe todos los errores de validación que puede devolver el servidor.</aside>

Code | Title | Descripción
--------- | ----------- | -----------
InvalidDocument | Tipo de documento inválido | El formato del documento no esta permitido, vuelve a tomar una foto de tu documento.
InvalidLoad | Problemas de conexión a Internet | Por favor, verifica que la conexión a internet de tu dispositivo sea adecuada. Si sigues teniendo el mismo problema, intenta conectarte a una red distinta o borrando el caché de tu navegador.
InvalidCountry | El país no es válido | El documento escaneado no es de un país válido, asegúrate de que el documento sea de un país permitido.
InvalidType | El tipo de documento no es válido | El documento escaneado no es un tipo de documento válido, asegúrate de que el documento sea un tipo permitido.
IncludeDeniedCountry | País no permitido | El documento escaneado no es de un país permitido, asegúrate de que el documento sea de un país válido.
IncludeDeniedType | Tipo de documento no permitido | El documento escaneado no es un tipo de documento permitido, asegúrate de que el documento sea un tipo válido.
Timeout | Tiempo de espera agotado | La sesión fue cancelada porque el usuario no pudo completar la verificación a tiempo.
ContextSwitch | Cambio de contexto | La sesión fue cancelada debido a que la aplicación fue terminada, puesta en suspensión, recibió una notificación del sistema operativo o se envió a segundo plano.
OrientationChange | Cambio de orientación | La sesión fue cancelada debido a un cambio de orientación del dispositivo durante la sesión.
LandscapeModeNotAllowed | Modo paisaje no permitido | La sesión fue cancelada porque el dispositivo está en modo horizontal. La experiencia de usuario en esta orientación es deficiente, por lo que se requiere modo vertical.
UserCancelled | Verificación cancelada | El usuario presionó el botón de cancelar y no completó la sesión.
UserCancelledRetryGuidance | El usuario canceló la orientación | El usuario presionó el botón de cancelar durante la guía de reintento.
UserCancelledCameraPermissions | Permisos de cámara cancelados | El usuario canceló la experiencia en el navegador mientras intentaba otorgar permisos de cámara.
LockedOut | Bloqueado | La sesión fue cancelada porque el usuario estaba en un estado de bloqueo.
CameraNotEnabled | Cámara no habilitada | La sesión fue cancelada porque la cámara no estaba habilitada.
DocumentNotReady | Documento no listo | La sesión fue cancelada porque el documento no estaba listo
CameraNotRunning | Cámara no activa | La sesión fue cancelada porque la cámara seleccionada no está activa.
StillLoadingResources | Cargando librerias | El SDK aún está cargando recursos
ResourcesCouldNotBeLoadedOnLastInit | Ha ocurrido un error al intentar iniciar la prueba de vida | No se pudieron cargar los recursos
DefaultError | Error en prueba de vida | La prueba de vida no es concluyente, vuelve a grabar un video donde se vea tu cara, y asegúrate de que salga nítida, sin sombras o brillos.
DefaultIdScanError | Error al escanear el documento | El documento escaneado no es concluyente, asegúrate de que la foto salga nítida, sin sombras o brillos.
UnknownInternalError | Error interno desconocido | La sesión fue cancelada debido a un error desconocido e inesperado. El SDK en el navegador utiliza diversas APIs de plataforma, incluyendo cámara, almacenamiento, seguridad, redes, entre otras. Este valor es un "catch-all" para errores experimentados durante el uso normal de estas API.

#### Resultado de validación del servidor

Después de enviar las capturas, el servidor procesa las validaciones del flujo. Un rechazo de [integridad documental](#integridad-del-documento-de-identidad) se comunica en el `value` público del item con `code` igual a `NotPassed` y un mensaje apropiado para el usuario. Este código también se utiliza para otras validaciones no aprobadas: por sí solo no identifica la causa ni implica que haya fallado la prueba de vida.

Ejemplo de `value` de un item en estado `error` cuyo siguiente intento requiere nuevas fotos del documento:

```json
{
  "code": "NotPassed",
  "message": "El documento no superó la validación de integridad. Vuelve a tomar las fotos del documento.",
  "itemsThatNeedToChange": [10],
  "retry": "document"
}
```

Atributo | Tipo | Descripción
--------- | ----------- | -----------
code | string | Código público del error. Un rechazo de integridad se comunica como `NotPassed`; otros errores pueden utilizar sus propios códigos.
message | string | Mensaje para mostrar al usuario. Puede indicar que el documento no superó la integridad, que el resultado no fue concluyente o que no fue posible completar la evaluación. El texto depende del idioma y puede cambiar; no lo compares literalmente para implementar reglas de negocio.
itemsThatNeedToChange | array de enteros | `optional` Identificadores de los items que deben corregirse. Los valores del ejemplo son ilustrativos; utiliza los que devuelve el flujo.
retry | string | `optional` Capturas requeridas para el siguiente intento: `document`, `liveness` o `both`. No es un código de causa del error y puede aparecer también en errores distintos de integridad.

Valor de retry | Captura que se debe repetir
--------- | -----------
`document` | Las fotos del documento.
`liveness` | La prueba de vida.
`both` | La prueba de vida y las fotos del documento.

Cuando solo falla la integridad y la prueba de vida puede reutilizarse, el flujo solicita nuevas fotos del documento. La reutilización depende de la vigencia de la sesión y de las validaciones del flujo; no se garantiza que siempre baste con repetir las fotos. Si `retry` no está presente, no asumas un reintento parcial: continúa con las instrucciones que entregue el flujo.

Los códigos internos de evaluación y su evidencia técnica no forman parte de este contrato público. El estado del item y su `value` se pueden consultar mediante la API y los eventos existentes [ContractItemUpdated](#propiedades-de-contractitemupdated) o [IdentityVerificationItemUpdated](#propiedades-de-identityverificationitemupdated).

### inevalidation

Code | Descripción
--------- | -----------
InvalidINE | El INE ingresado no es válido.
RequiredUser | El usuario es requerido.
MissingIdScan | No se ha obtenido la información del ID correctamente.
InvalidIdScan | Hubo un error en la extracción de información del documento.
INEVerificationError | Ocurrió un error verificando la INE.

### ficoscore

Code | Descripción
--------- | -----------
FicoScoreInvalid | El score obtenido es {{score}}. Se requiere como mínimo {{min-score}}.
FicoScoreFailed | No fue posible obtener el Fico Score.

### nationalidentities

Code | Descripción
--------- | -----------
RestrictedDocument | El documento ingresado ha sido rechazado.
DifferentSignerName | El nombre que figura en el documento no coincide con el destinatario de esta identificación.
EmptyIdScan | No se detecto ningún texto en la imagen de documento.
ExceededThreshold | Las información detectada en el documento no es correcta.
UnsupportedDocumentType | El documento detectado no es aceptado por este proceso.
ValidationError | La validación de identidad no fue exitosa.

### cavali

<aside class="notice">Estos errores ocurren después de la firma, cuando Keynua envía el Pagaré a CAVALI. No son una respuesta HTTP: el item <code>cavali</code> pasa a <code>error</code> y se consulta con <a href="#obtener-un-contrato">obtener un contrato</a> o llega en el webhook <code>ContractItemUpdated.e</code>. Las reglas que se validan al crear el contrato están en <a href="#validaciones-de-cavalidata">Validaciones de cavaliData</a>.</aside>

Code | Descripción
--------- | -----------
InvalidCavaliData | Los datos del Pagaré no cumplen una regla con la información capturada en la firma (por ejemplo, el documento de un participante). `message` indica la regla, con los mismos textos de [Validaciones de cavaliData](#validaciones-de-cavalidata) o: `The document number and the name of the client/spouse/representative/guarantee are required`, `The guarantee civilStatus is required`, `A client with RUC document must have at least one legal representative`, `A guarantee with RUC document must have at least one legal representative`.
InvalidUser | Un `userId` de `cavaliData` no corresponde a ningún participante de `users`.
InvalidParticipantCode | La cuenta no tiene código de participante de CAVALI configurado. Contacte a Keynua.
CavaliAPIValidationError | CAVALI rechazó el Pagaré. `message` trae el texto de CAVALI con el prefijo `Cavali: ` (ver tabla siguiente). `Cavali: Invalid request body` indica que CAVALI rechazó el cuerpo, típicamente por un correo electrónico inválido de algún participante.
CavaliAPIServerError | Error interno de CAVALI. Keynua reintenta automáticamente antes de marcar el error.
CavaliAPIUnauthorized, CavaliAPIForbidden, CavaliAPIUnexpectedResponse | Problemas de acceso o respuesta inesperada del servicio de CAVALI. Contacte a Keynua.

Mensajes de CAVALI (en `message`, sin el prefijo):

Mensaje | Descripción
--------- | -----------
Error de duplicidad de Pagaré | Su institución ya registró un Pagaré con ese `uniqueCode`.
PRODUCTO no disponible para la BANCA ingresada | `product` no pertenece a `banking`.
BANCA no disponible para su usuario | `banking` no está habilitada para su institución en CAVALI.
La fecha expirationDate debe ser mayor que la fecha issuedDate | Fechas invertidas.
Uno de los campos enviados no es válido | Valor rechazado por CAVALI (por ejemplo, un garante repetido).
La longitud de uno de los campos enviados no es válida | Texto más largo que el máximo de CAVALI.
El formato de uno de los campos enviados no es válido | Formato inválido (fechas, correos).
Los campos: … deben ser alfanuméricos / numéricos | `uniqueCode`, `creditNumber` o `numberDocument` con caracteres no permitidos para el tipo de documento.
El titular no está asociado a la Cuenta | El cliente no está asociado a la cuenta de su institución en CAVALI.
La firma enviada no es válida | El archivo de firma no es válido o es muy antiguo.
EL SERVICIO NO SE ENCUENTRA DISPONIBLE | Error no controlado en CAVALI. Reintentar más tarde.

## Customizar opciones de un item por usuario

Las opciones de los items que se encuentran establecidas en el template del contrato pueden ser customizadas para un usuario en especifico. Estas se indican para cada tipo de item que el usario tenga asignado en su proceso de firma. Las opciones deben ir dentro del atributo **items** de la **metadata** del usuario durante la creacion del contrato.

Esta configuración de puede aplicar a los siguientes items:

```json
{
	"name": "some:user-name",
	"groups": ["signers"],
	// Some user attributes...
	"metadata": {
		"items": {
			"terms": {
				"table": {
					"title": "CONDICIONES DEL CRÉDITO",
					"items": [
						{
							"title": "Monto del crédito",
							"value": "S/ 6000.00"
						},
						{
							"title": "Fecha del primer pago",
							"value": "28/07/2021"
						},
						// Some items...
					]
				}
			}
		}
	}
}
```

### Terms:

![terms-example](../images/terms-example.png)

# Proceso de firma vía API

Por defecto, Keynua ofrece al usuario completar el flujo de firma mediante la web de Keynua, sin necesidad de descargar un App o hacer algún registro previo. Esta web de Keynua puedes integrarla a tu propio dominio o a tu App móvil mediante un WebView, siguiendo las instrucciones que se detallan en esta [documentación](https://github.com/Keynua/public-docs/wiki/Widget)

Puedes usar las APIs de esta sección si lo que quieres es crear tu front personalizado para el flujo de firma. Luego de recibir los inputs del usuario, los procesaremos y validaremos según el flujo de firma que estés usando.

Antes de comenzar, debes reconocer los Items que necesitas enviar de acuerdo a los [Tipos de Item](#tipos-de-item) "User Input" que tiene el template que estás usando.

**Flujo lógico**
![sign_process](../images/flujofirma.jpeg)

**Flujo lógico - Error**
![sign_process_error](../images/flujofirma_error.jpeg)

<aside class="warning">Cada template, puede tener distintos itemIds y tipos de Items. Por ello es importante validar esta información para cada uno de los templateIds que estés usando</aside>

## Obtener Items pendientes

Con este API podrás obtener un resumen de los Items que están pendientes a ser enviados. Es muy importante obtener el tipo de item que está pendiente a ser enviado, el itemId y el item version. **El item version cambiará por cada intento de envío que hagas**. Por ejemplo; si subes una foto de un documento que no es reconocido como el documento del país, devolveremos un error en el item de validación de formato del documento, pero el itemId y version que enviarás debe corresponder a la imagen del documento.

```json
{
  "id": "4d50f870-xxxx-xxxx-xxxx-1b50872e31d5e1",
  "templateId": "keynua-peru-default",
  "userName": "Usuario Prueba",
  "views": [
    {
      "id": "view_2_0",
      "type": "input",
      "input": {
        "id": 2,
        "type": "terms",
        "userId": 0,
        "version": 0,
        "title": "Aceptación de Términos"
      }
    },
    {
      "id": "view_3_0",
      "type": "input",
      "input": {
        "id": 3,
        "type": "documents",
        "userId": 0,
        "version": 0,
        "title": "Revisión de Documentos"
      }
    },
    {
      "id": "dniView",
      "type": "input",
      "input": {
        "id": 4,
        "type": "text",
        "userId": 0,
        "version": 0,
        "title": "Nº DNI"
      }
    },
    {
      "id": "imageDniView",
      "type": "input",
      "input": {
        "id": 5,
        "type": "image",
        "userId": 0,
        "version": 0,
        "title": "Foto del DNI"
      }
    },
    {
      "id": "videoView",
      "type": "input",
      "input": {
        "id": 6,
        "type": "video",
        "userId": 0,
        "version": 0,
        "title": "Videofirma"
      }
    }
  ]
}

```

### HTTP Request

`POST /contracts/v1/sign`

### Headers

Key | Value
--------- | -----------
Content-Type | application/json

### Body

Atributo | Tipo | Descripción
--------- | ----------- | -----------
token | string | El token del usuario del cual se obtendrá la información

### Response body

Nombre | Tipo | Descripción
-------|------|------------
id | string | Identificador único del contrato (contractId)
templateId | string | Identificador de la plantilla utilizada
userName | string | Nombres del usuario que firma el contrato
views | array | Lista de vistas del contrato
views.id | string | Identificador único de la vista
views.type | string | Tipo de vista, puede ser `info` o `input`. **Los que nos interesan son sólo los de tipo `input`**
views.input | object | Si es un view de tipo `input`, obtendrás este objeto con más detalle
views.input.type | string | Tipo de Item, puede ser cualquiera de estos [ItemValues](#item-values)
views.input.id | number | Id del item, corresponde al valor de itemId
views.input.version | number | Versión actual del item
views.input.userId | number | Identificador del usuario
views.input.title | string | Título del item

## Enviar un archivo multimedia

Para poder enviar un archivo multimedia, debes conocer previamente los archivos que necesitas subir. El procedimiento se debe repetir por cada archivo que subirás, solo aplica para los items de tipo `image` y `video`.

### Paso 1: solicitar la información antes de subir un archivo

> Body payload

```json
{
  "token": "some:user:token",
  "name": "some_file.jpg"
}
```

> Si la solicitud fue satisfactoria, la respuesta tendrá la información para que puedas subir el contenido del archivo

```json
{
  "linkId": "some:id",
  "url": "https://some:url:for:upload",
  "method": "PUT",
  "headers": {
    "Content-Type": "image/jpeg",
    "x-amz-tagging": "account-id={accountId}",
	"{another-key}": "{another-val}"
  }
}
```
> Ten en cuenta que {another-key} y {another-val} se refieren a posibles valores que podemos devolver y que deben ser enviados en el paso 2

### HTTP Request

`POST /contracts/v1/sign/upload`

### Headers

Key | Value
--------- | -----------
Content-Type | application/json

### Body

Atributo | Tipo | Descripción
--------- | ----------- | -----------
token | string | El token del usuario del cual se actualizará el item
name | string | El nombre del archivo que se va a subir. Debe incluir su extensión

### Paso 2: subir el contenido del archivo

```shell
curl --request PUT \
  --url 'https://some:url:for:upload' \
  --header 'content-type: image/jpeg' \
  --header {another-key}: {another-val} \
  --data-binary "@some_file.jpg"
```

```javascript
const axios = require("axios");
const fs = require("fs");

// Read image file
const image = fs.readFileSync("some_file.jpg");

// Send PUT request
axios
  .put(
    "https://some:url:for:upload",
    image,
    {
      headers: {
        "Content-Type": "image/jpeg",
		{another-key}: {another-val}
      },
    }
  )
  .then((response) => {
    console.log(response.data);
  })
  .catch((error) => {
    console.log(error);
  });
```

> Ten en cuenta que {another-key} y {another-val} se refieren a posibles valores que se retornarán en el paso 1 y que deben ser enviados obligatoriamente en este paso. Si no hubo errores al subir el archivo, se retornará el código de estado 200

Con la información obtenida en el paso 1, se subirá el archivo. **IMPORTANTE: Ten en cuenta enviar los headers recibidos en el paso 1**

<aside class="warning">Los archivos no deben pesar más de 1MB y el video no debe tener una duración de más de 15 segundos</aside>

### HTTP Request

`PUT {URL-STEP-1}`

### Headers

Key | Value
--------- | -----------
Content-Type | {Content-Type-Step-1}
{another-key} | {another-value} (Hace referencia a otro header que se puede haber enviado en el paso1)

<aside class="warning">Ten en cuenta que <code>{another-key}</code> y <code>{another-val}</code> se refieren a posibles valores que se retornarán en el paso 1 y que deben ser enviados obligatoriamente en este paso</aside>

### Body

El archivo en binario de no más de 1MB y video de no más de 15 segundos de duración

## Enviar información de firma

Luego de detectar los Items que debes enviar, puedes usar este API para finalmente enviar la información de firma por cada Item. Los Items que podrás enviar son los Items "User Input" como por ejemplo la aceptación de Términos y Condiciones, la visualización de Documentos, un texto y los archivos multimedia como imagen y video.

```shell
curl --request PUT \
  --url https://api.stg.keynua.com/contracts/v2/sign/batch \
  --header 'Content-Type: application/json' \
  --data '{
	"token": "USER-TOKEN-HERE",
	"items": [
		{
			"itemId": 0,
			"version": 0,
			"value": {
				"viewedAt": "2023-03-30T20:15:30.001Z"
			}
		},
		{
			"itemId": 1,
			"version": 0,
			"value": {
				"opened": true
			}
		},
		{
			"itemId": 2,
			"version": 0,
			"value": {
				"text": "46464646"
			}
		},
		{
			"itemId": 3,
			"version": 0,
			"value": {
				"linkId": "LINK-ID-HERE"
			}
		}
	]

}'
```

### HTTP Request

`PUT /contracts/v2/sign/batch`

### Headers

Key | Value
--------- | -----------
Content-Type | application/json

### Body

Atributo | Tipo | Descripción
--------- | ----------- | -----------
token | string | El token del usuario del cual se actualizará la información
items | array | Arreglo de [Item Values](#item-values) a enviar
otpToken | string | El token de otp necesario **solo** para los contratos que utilizan otp.

### Response body

Nombre | Tipo | Descripción
--------- | ----------- | -----------
ok | boolean | Si se ha recibido la información correctamente, obtendrás `true`

### Item Values

Atributo | Tipo | Descripción
--------- | ----------- | -----------
itemId | integer | El identificador del item
version | integer | La versión actual del item. Ten en cuenta que en caso de un error, esta versión aumentará y deberás usar siempre el último valor. Por ello es importante obtener la último versión mediante el API [Obtener Items pendientes](#obtener-items-pendientes)
value | object | El value a enviar por cada tipo de Item. En las siguientes tablas podrás ver el detalle del value a enviar por cada tipo de item

### Item de Términos y Condiciones

Atributo | Tipo | Descripción
--------- | ----------- | -----------
viewedAt | string | ISO String de la fecha

### Item de Documentos

Atributo | Tipo | Descripción
--------- | ----------- | -----------
opened | boolean | Si los archivos fueron abiertos

### Item de Texto

Atributo | Tipo | Descripción
--------- | ----------- | -----------
text | string | Valor del texto

### Archivos multimedia (image/video)

Atributo | Tipo | Descripción
--------- | ----------- | -----------
linkId | string | linkId obtenido en el paso 1 de [Enviar un archivo multimedia](#enviar-un-archivo-multimedia)

# Configuración dinámica del template

```shell
curl --request PUT \
  --url https://api.stg.keynua.com/contracts/v1 \
  --header 'x-api-key: YOUR-API-KEY-HERE' \
  --header 'authorization: YOUR-API-TOKEN-HERE' \
  --header 'content-type: application/json' \
  --data '{
  "title": "Contract created by API",
  "language": "es",
  "userEmailNotifications": true,
  "templateOptions": {
		"classesId": "custom-classes-v2",
		"stages": [
		   {
			  "groups": [
				 {
					"name": "Firmantes",
					"type": "signers",
					"views": {
						"nothingMore": "nothing-more-custom",
						"finished": "finished",
						"validating": "validating-custom",
						"items": {
						   "terms": "terms-basic",
						   "documents": "documents-v1",
						   "documentNumber": "document-number-dni",
						   "idFront": "image-front-dni",
						   "idBack": "image-back-dni",
						   "videoSignature": "video-signature"
						}
					},
					"documentSides": "both",
					"documentType": "pe-dni",
					"allowsUpdateItemTypes": [
					   "detectlabels",
					   "facematch",
					   "checklabels"
					],
					"documentValidations": [
					   "verify-content-reniec",
					   "expiration-date"
					],
					"signatureTypes": [
					   "video-signature"
					],
					"allViewsAtOnce": true,
					"prefilledActive": true,
					"workingMessages": {
					   "approvalMessageTitle": "Tu solicitud está en proceso. Por favor comunícate con nuestro Call Center."					},
					"errorMessages": {
					   "contentReniecUnmatchedTitle": "El número del DNI registrado: {documentNumber}, no coincide con el número del DNI de la foto",
					   "contentReniecUnmatchedSubtitle": "Contáctanos para mayor información: respondepe@example.com"
					},
					"dynamicFields": [
						{
							"name": "Foto recibo agua o Luz",
							"type": "image",
							"viewId": "imagereciboview",
							"options": {
								"orientation": "vertical",
								"overlay": true,
								"camera": "environment",
								"invalidExtensions": [
								  ".pdf",
								  ".mp4"
								]
							}
						}
					],
					"minimumScore": {
						"idfront": 30,
						"idback": 30,
						"liveness-detection": 50,
						"idfront-approval": 50,
						"idback-approval": 60,
						"reniec-video-approval": 80,
						"reniec-idfront-approval": 80
					},
					"matchPercent": {
						"reniec-idfront": 30,
						"reniec-video": 60
					},
					"validateMinAge": 18,
					"reviewEachDocument": false,
					"disableNotification": true,
					"disableReminder": true,
					"skipSurveyEmail": true,
					"maskDocumentNumberValue": true
				 }
			  ]
		   }
		]
	},
  "documents": [
    {
      "name": "DocumentPdf.pdf",
      "base64": "YOUR-BASE64-PDF-HERE"
    }
  ],
  "users": [
    {
      "name": "Manuel Silva",
      "email": "msilva@keynua.com",
	  "groups": [ "signers" ]
    }
  ]
}'
```

```javascript
const https = require("https");

const data = JSON.stringify({
  title: 'Contract created by API',
  language: 'es',
  userEmailNotifications: true,
  templateOptions: {
		"classesId": "custom-classes-v2",
		"stages": [
		   {
			  "groups": [
				 {
					"name": "Firmantes",
					"type": "signers",
					"views": {
						"nothingMore": "nothing-more-custom",
						"finished": "finished",
						"validating": "validating-custom",
						"items": {
						   "terms": "terms-basic",
						   "documents": "documents-v1",
						   "documentNumber": "document-number-dni",
						   "idFront": "image-front-dni",
						   "idBack": "image-back-dni",
						   "videoSignature": "video-signature"
						}
					},
					"documentSides": "both",
					"documentType": "pe-dni",
					"allowsUpdateItemTypes": [
					   "detectlabels",
					   "facematch",
					   "checklabels"
					],
					"documentValidations": [
					   "verify-content-reniec",
					   "expiration-date"
					],
					"signatureTypes": [
					   "video-signature"
					],
					"allViewsAtOnce": true,
					"prefilledActive": true,
					"workingMessages": {
					   "approvalMessageTitle": "Tu solicitud está en proceso. Por favor comunícate con nuestro Call Center."					},
					"errorMessages": {
					   "contentReniecUnmatchedTitle": "El número del DNI registrado: {documentNumber}, no coincide con el número del DNI de la foto",
					   "contentReniecUnmatchedSubtitle": "Contáctanos para mayor información: respondepe@example.com"
					},
					"dynamicFields": [
						{
							"name": "Foto recibo agua o Luz",
							"type": "image",
							"viewId": "imagereciboview",
							"options": {
								"orientation": "vertical",
								"overlay": true,
								"camera": "environment",
								"invalidExtensions": [
								  ".pdf",
								  ".mp4"
								]
							}
						}
					],
					"minimumScore": {
						"idfront": 30,
						"idback": 30,
						"liveness-detection": 50,
						"idfront-approval": 50,
						"idback-approval": 60,
						"reniec-video-approval": 80,
						"reniec-idfront-approval": 80
					},
					"matchPercent": {
						"reniec-idfront": 30,
						"reniec-video": 60
					},
					"validateMinAge": 18,
					"reviewEachDocument": false,
					"disableNotification": true,
					"disableReminder": true,
					"skipSurveyEmail": true,
					"maskDocumentNumberValue": true
				 }
			  ]
		   }
		]
	},
  documents: [
    {
      name: 'DocumentPdf.pdf',
      base64: 'YOUR-BASE64-PDF-HERE'
    },
  ],
  users: [
    {name: 'Manuel Silva', email: 'msilva@keynua.com', groups: ['signers']}
  ]
});

const options = {
  method: "PUT",
  hostname: "api.stg.keynua.com",
  path: "/contracts/v1",
  headers: {
    "x-api-key": "YOUR-API-KEY-HERE",
    "authorization": "YOUR-API-TOKEN-HERE",
    "content-type": "application/json",
    "content-length": data.length
  }
};

const req = https.request(options, function (res) {
  const chunks = [];

  res.on("data", function (chunk) {
    chunks.push(chunk);
  });

  res.on("end", function () {
    const body = Buffer.concat(chunks);
    console.log(body.toString());
  });
});


req.on('error', (error) => {
  console.error(error)
});

req.write(data);
req.end();
```

> Si el contrato fue creado satisfactoriamente, el API retorna un Json estructurado como aparece en la sección de [Contratos](#contratos)

Describe las opciones que podemos enviar en el atributo `templateOptions` al crear el contrato

Atributo | Tipo | Descripción
--------- | ----------- | -----------
mock | boolean | Default `false`. Forma anterior de probar: al armar la plantilla se omiten los pasos de validación de identidad. No simula resultados. El detalle y la forma actual, por número de documento, están en [Entorno de pruebas](#entorno-de-pruebas)
classesId | string | Id del registro de `Custom Classes`
global | objeto | [Configuraciones globales](#configuraciones-globales) del template
stages | array | Contiene las [estapas](#stages) del template

## Configuraciones globales

Atributo | Tipo | Descripción
--------- | ----------- | -----------
maximumSigningAttempts | integer | `optional` Indica la cantidad máxima de intentos de firma de un usuario
autoRefresh | integer | `optional` Indica el tiempo mínimo en segundos de espera en el que se actualiza el widget automáticamente al finalizar el envío de firma. Si está activado se muestra una nueva vista para indicar el progreso.
contractApproval | boolean | `optional` Activa la funcionalidad de aprobación de contratos, ver detalle del api para [Aprobar un Contrato](#aprobacion-de-un-contrato)

## Stages

Los Stages no solo contienen las configuraciones de los grupos, tambien indica cuando inicia la ejecucion de sus items puesto que se ejecutan si y solo si el stage previo finaliza.

Atributo | Tipo | Descripción
--------- | ----------- | -----------
groups | array | Configuraciones de los [grupos](#grupos).

### Grupos

Los grupos incluyen los siguientes tipos: `viewers`, `signers` y `bulk`.

**Viewers**

Atributo | Tipo | Descripción
--------- | ----------- | -----------
name | string | Nombre del grupo, este mismo nombre tendrías que agregarlo a cada usuario que quieras que pertenezca a este gurpo al [crear el contrato](#crear-un-contrato)
type | enum | `viewers`
dynamicFields | array | Agrega [items customizados](#items-customizados) al flujo.
removeUserInput | boolean |  Indica si el visor no debe completar el input `text` ingresando su nombre o rol en el flujo. Si se envía `true`, el usuario no tendrá que realizar ninguna acción y solo se le enviará una notificación avisándole que va en copia y otra notificación cuando finalice el contrato.
rejectDocuments | boolean | Indica si el visor puede rechazar el documento

**Signers**

Atributo | Tipo | Descripción
--------- | ----------- | -----------
name | string | Nombre del grupo, este mismo nombre tendrías que agregarlo a cada usuario que quieras que pertenezca a este gurpo al [crear el contrato](#crear-un-contrato)
type | enum | `signers`
documentType | string | El tipo de documento que se quiere validar. Ver tabla de los [tipos de documentos](#documentos-de-identidad-soportados) soportados
documentSides | string | Lados del documento de identidad. Puede ser `both`, `back` o `frontal`
signatureTypes | array | Indica los tipos de firma. Puede ser `selfie`, `video-signature`, `draw`, `digital-signature` y `reniec-idaas`. `reniec-idaas` verifica al firmante con ID Perú, la app de RENIEC: el firmante escribe su DNI y valida su rostro en la app. Solo con `documentType` `pe-dni` o `pe-dni-ce`. Si el firmante elige carné de extranjería, el paso se omite. No se combina con `reniec` en `facematch` ni con `verify-content-reniec` en `documentValidations`
facematch | array | Indica los items a los cuales se le aplicará el reconocimiento facial. Puede ser `selfie`, `liveness`, `video-signature`, `reniec` y `document-frontal`
liveness3D | boolean | Incluir validación 3D
idDocumentIntegrity | boolean | `optional` Activa (`true`) o desactiva (`false`) la [integridad documental](#integridad-del-documento-de-identidad) para los items de captura documental compatibles de este grupo. Prevalece sobre el flag del contrato, incluso si se envía `false`. Si se omite, hereda el flag del contrato. No agrega captura documental ni liveness por sí solo.
documentValidations | array | Indica las opciones de validación que puedes agregar a los documentos. Puede ser `verify-content-reniec`, para comparar que los datos de la foto del DNI coincidan con Reniec (Sólo Perú) o `expiration-date`, para comprobar que el documento de identidad no ha expirado aún o `verify-id-number`, para comprobar que el número de documento ingresado en el flujo de firma se encuentre en el documento.
countries | array | Indica los países cuyos documentos de identidad son aceptados. Solo disponible para OCR 3D. Los valores permitidos deben cumplir con la convención **ISO 3166-1 alpha-3**.
idTypes | array | Indica los tipos de documentos aceptados. Solo disponible para OCR 3D. Los valores permitidos son: `ID Card`, `Driver License`, `Passport`.
views | object | [Vistas customizadas](#vistas-customizadas) del template
dynamicFields | array | Agrega [items customizados](#items-customizados) al flujo
uploadSelfieButton | boolean | Sirve para mostrar el botón nativo para subir la foto de selfie en el flujo de firma.
uploadVideoButton | boolean | Sirve para mostrar el botón nativo para subir el video en el flujo de firma.
showReniecNames | boolean | Sirve para mostrar los nombres del usuario que se obtienen de reniec en el pdf final
placeholders | objeto | Sirve para persolizar textos en las vistas del flujo de firma. Por el momento el único atributo disponible es `documentName`. Este campo es opcional, si no se ingresa se usaran los valores por defecto según corresponda.
maxNamesDifference | float | Porcentaje de similitud entre los nombres y apellidos que extrae del documento y reniec, la sensibilidad se encuentra en el intervalo de 0 a 1, mientras más se acerque a 0 la validación es más estricta. Por ejemplo: 0.5 indica una sensibilidad intermedia.
prefilledActive | boolean | Activa los `prefilled items`, para que el creador del contrato pueda pre-rellenar el número de documento del firmante. Cuando se activa esta opción, el valor que debes ingresar como targetId dentro de cada user es **documentNumber**. Más referencia en la sección de [crear contrato](#crear-un-contrato)
reviewEachDocument | boolean | Indica si se debe debe obligar al firmante a abrir todos los documentos para poder continuar con la firma
disableNotification | boolean | Indica si se quiere omitir el correo de inicio
disableReminder | boolean | Indica si se quiere omitir el recordatorio
skipSurveyEmail | boolean | Indica si se quiere omitir la encuesta de satisfacción
allViewsAtOnce | boolean | Esta modalidad muestra todos los pasos del flujo de firma en vertical
maskDocumentNumberValue | boolean | Oculta el número de documento ingresado en caso de error
validateMinAge | number | Edad minima del firmante permitida. Disponible para validaciones gubernamentales
denyInstructionsGrade | boolean | Si activas esta opción, se devolverá un error si el DNI evaluado tiene el grado de Instrucción de Iletrado o Educación Especial. **Para contratos, esta opción está activa por defecto**
minimumScore | objeto | Customizar la sensibilidad de las validaciones de identidad. Para más detalle consultar la sección [Customizar validaciones](#customizar-validaciones)
matchPercent | objeto | Customizar la sensibilidad de las validaciones de reconocimiento facial. Para más detalle consultar la sección [Customizar validaciones](#customizar-validaciones)
workingMessages | objeto | Customizar mensajes del flujo de firma en progreso. Para más detalle consultar la sección [Customizar mensajes](#customizar-mensajes)
errorMessages | objeto | Customiar mensaje de error del flujo de firma. Para más detalle consultar la sección [Customizar mensajes](#customizar-mensajes)

**Bulk (Firma gerentes)**

Atributo | Tipo | Descripción
--------- | ----------- | -----------
name | string | Nombre del grupo, este mismo nombre tendrías que agregarlo a cada usuario que quieras que pertenezca a este gurpo al [crear el contrato](#crear-un-contrato)
type | enum | `bulk`
requiredItems | array | El arreglo puede contener los siguientes elementos: `video`, `imagesign`, `visto` e `image`

### Vistas customizadas

Las vistas personalizadas permiten modificar la apariencia del Widget dinámicamente.

El atributo de `views` debe completarse con la siguiente estructura:

![views](../images/custom-views.png)

Nombre | Descripción
--------- | -----------
`expired` | Personalizar vista de expiración del contrato
`finished` | Personalizar vista de finalización del contrato
`deleted` | Personalizar vista de contrato eliminado
`nothingMore` | Personalizar vista de firma enviada
`validating` | Personalizar vista de validación de firma
`maxAttempts` | Personalizar vista de bloqueo por máximo de intentos de firma
`pending` | Personalizar vista de flujo de firma pendiente
`viewers` | Personalizar vista de Vistos buenos
`terms` | Vista asignada al `input` de términos y condiciones.
`documents` | Vista asignada al `input` de Documentos.
`documentNumber` | Vista asignada al `input` de Número de documento.
`idFront` | Vista asignada al `input` de Foto frotal del documento de identidad.
`idBack` | Vista asignada al `input` de Foto posterior del documento de identidad.
`drawnSignature` | Vista asignada al `input` de firma dibujada.
`selfie` | Vista asignada al `input` de Foto Selfie.
`videoSignature` | Vista asignada al `input` de Video firma.

### Items customizados

Los items customizado tienen una estructura base en cual cambian los `options` acorde a su tipo. Los tipos disponibles: `image`, `text` y `video`.

Atributo | Tipo | Descripción
--------- | ----------- | -----------
name | string | Nombre del item
type | string | Puede ser `image`, `text` o `video`
prefilledId | string | Si tenemos el atributo `prefilledActive` activado podemos especificar el id de referencia para ingresar el valor del item
viewId | string | Id de la vista customizada
options | object | Opciones del item

Opciones del item:

- Imagen (`image`)

Atributo | Tipo | Descripción
--------- | ----------- | -----------
btnLabel | string | Texto del botón principal
invalidExtensions | array | Extensiones inválidas
placeholderImgName | string | Id de la ilustración del item
orientation | string | Orientación de la cámara. Puede ser `horizontal` o `vertical`
camera | string | Tipo de cámara. Puede ser `environment` o `user`

* Texto (`text`)

Atributo | Tipo | Descripción
--------- | ----------- | -----------
regex | string | Validación del formato
type | string | Tipo del input. Puede ser `text`, `number` o `tel`
minLength | number | Longitud máxima del input
maxLength | number | Longitud mínima del input

+ Video (`video`)

Atributo | Tipo | Descripción
--------- | ----------- | -----------
btnLabel | string | Texto del botón principal
invalidExtensions | array | Extensiones inválidas
placeholderImgName | string | Id de la ilustración del item
orientation | string | Orientación de la cámara. Puede ser `horizontal` o `vertical`
camera | string | Tipo de cámara. Puede ser `environment` o `user`
hideNativeButton | boolean | Oculta botón de la cámara nativa

### Customizar mensajes

Customizar mensajes de un flujo en proceso:

Atributo | Tipo | Descripción
--------- | ----------- | -----------
approvalMessageTitle | string | Título de la aprobación manual
approvalMessageSubtitle | string | Subtítulo de la aprobación manual

Customizar mensajes de error:

Atributo | Tipo | Descripción
--------- | ----------- | -----------
idNumberUnmatchedTitle | string | Título del mensaje cuando el número de documeto es inválido
idNumberUnmatchedSubtitle | string | Subtítulo del mensaje cuando el número de documeto es inválido
contentReniecUnmatchedTitle | string | Título del mensaje cuando el contenido del documento es inválido
contentReniecUnmatchedSubtitle | string | Subtítulo del mensaje cuando el contenido del documento es inválido

### Customizar validaciones

Customizar validaciones de identidad:

Atributo | Tipo | Descripción
--------- | ----------- | -----------
idfront | number | Validación del formato frontal del documento
idback | number | Validación del formato posterior del documento
idfront-approval | number | Aprobación manual de la parte frontal del documento
idback-approval | number | Aprobación manual de la parte posterior del documento
liveness-detection | number | Aprobación manual de la prueba de vida
video-idfront-approval | number | Aprobación manual entre video y la parte frontal del documento
reniec-idfront-approval | number | Aprobación manual entre reniec y la parte frontal del documento
reniec-video-approval | number | Aprobación manual entre reniec y la video firma
reniec-liveness-approval | number | Aprobación manual entre reniec y prueba de vida
video-liveness-approval | number | Aprobación manual entre video firma y prueba de vida
selfie-reniec-approval | number | Aprobación manual entre selfie y reniec
selfie-idfront-approval | number | Aprobación manual entre selfie y la parte frontal del documento

Customizar validaciones de reconocimiento facial:

Atributo | Tipo | Descripción
--------- | ----------- | -----------
video-idfront | number | Facematch entre video firma y la parte frontal del documento
reniec-idfront | number | Facematch entre reniec y la parte frontal del documento
reniec-video | number | Facematch entre reniec y video firma
reniec-liveness | number | Facematch entre reniec y prueba de vida
video-liveness | number | Facematch entre video firma y prueba de vida
selfie-reniec | number | Facematch entre selfie y reniec
selfie-idfront | number | Facematch entre selfie y la parte frontal del documento

# Documentos de identidad soportados

id | Descripción
--------- | -----------
`pe-dni` | Documento de identidad Perú
`pe-ce` | Carné de extrangerīa Perú
`passport` | Pasaporte
`co-cedula` | Cédula Colombiana
`br-denatran` | Denatran Brasil
`cl-cedula` | Cédula Chile
`mx-ife` | Documento de identidad Mexico (IFE)
`sv-dui` | DUI (El Salvador)
`pa-id` | Cédula panameña
`ar-id` | Cédula argentina
`br-id` | Cédula brasilera
`bo-id` | Cédula boliviana
`cr-id` | Cédula costarricense
`cu-id` | Cédula cubana
`ec-id` | Cédula ecuatoriana
`gt-id` | Cédula guatemalteca
`hn-id` | Cédula hondureña
`ni-id` | Cédula nicaraguense
`py-id` | Cédula paraguaya
`pr-id` | Cédula puertorriqueña
`do-id` | Cédula dominicana
`uy-id` | Cédula uruguaya
`us-id` | Licencia de conducir
`ve-id` | Cédula venezolana
`ch-cedula` | Cédula chilena
`global` | Global

# Deceval

Permite asociar un Pagaré emitido en el sistema de Deceval a un contrato.

<aside class="warning">Si quieres crear contratos con Deceval, debes contactar al equipo de soporte de Keynua</aside>

## Restricciones

1. El objeto `decevalData` se debe agregar a los flags en la [creación del contrato](#crear-un-contrato).
1. Todos los usuarios del contrato que se agregan mediante el atributo `users` deben pertenecer al grupo de firmantes del proceso si y solo si participan en el Pagaré.

## Flujo de firma

1. Registrar giradores.
1. Creación del Pagaré en Deceval.
1. Usuario realiza la firma del contrato mediante el Widget de keynua.
1. Se ejecuta el item de firma Deceval: Este item usa la accion "FirmarPagares" del servicio de
Deceval para registrar la firma del participante.
1. Se ejecuta el item de validación del Pagaré: consulta el estado del Pagaré en el sistema de Deceval mediante la acción "ConsultarPagares" para guardar el documento generado en el contrato y adjuntarlo al pdf final.

## Crear girador natural

```ruby
require 'uri'
require 'net/http'
require 'openssl'

url = URI("https://api.stg.keynua.com/deceval/v1/crear-girador-natural")

http = Net::HTTP.new(url.host, url.port)
http.use_ssl = true
http.verify_mode = OpenSSL::SSL::VERIFY_NONE

request = Net::HTTP::POST.new(url)
request["authorization"] = 'YOUR-API-TOKEN-HERE'
request["x-api-key"] = 'YOUR-API-KEY-HERE'
request["content-type"] = 'application/json'
request.body = "{\n  \"girador\": {\n    \"nombresNat_Nat\": \"Nombre\",\n    \"correoElectronico\": \"prueba@example.com\",\n    \"primerApellido_Nat\": \"Apellido 1\",\n    \"segundoApellido_Nat\": \"Apellido 2\",\n    \"numeroCelular\": \"2348458734\",\n    \"estadoCivil\": \"soltero\",\n    \"direccion1PersonaGrupo_PGP\": \"Domicilio 1\",\n    \"telefono1PersonaGrupo_PGP\": \"3495852343\",\n    \"fechaExpedicion_Nat\": \"2021-09-01\",\n    \"fechaNacimiento_Nat\": \"2021-09-01\",\n    \"fkIdDepartamentoExpedicion_Nat\": \"11\",\n    \"fkIdCiudadExpedicion_Nat\": \"11001\",\n    \"fkIdTipoDocumento\": \"1\",\n    \"numeroDocumento\": \"523642456\"\n  }\n}"

response = http.request(request)
puts response.read_body
```

```python
import http.client

conn = http.client.HTTPSConnection("api.stg.keynua.com")

payload = "{\n  \"girador\": {\n    \"nombresNat_Nat\": \"Nombre\",\n    \"correoElectronico\": \"prueba@example.com\",\n    \"primerApellido_Nat\": \"Apellido 1\",\n    \"segundoApellido_Nat\": \"Apellido 2\",\n    \"numeroCelular\": \"2348458734\",\n    \"estadoCivil\": \"soltero\",\n    \"direccion1PersonaGrupo_PGP\": \"Domicilio 1\",\n    \"telefono1PersonaGrupo_PGP\": \"3495852343\",\n    \"fechaExpedicion_Nat\": \"2021-09-01\",\n    \"fechaNacimiento_Nat\": \"2021-09-01\",\n    \"fkIdDepartamentoExpedicion_Nat\": \"11\",\n    \"fkIdCiudadExpedicion_Nat\": \"11001\",\n    \"fkIdTipoDocumento\": \"1\",\n    \"numeroDocumento\": \"523642456\"\n  }\n}"

headers = {
    'x-api-key': "YOUR-API-KEY-HERE",
    'authorization': "YOUR-API-TOKEN-HERE",
    'content-type': "application/json"
    }

conn.request("POST", "/deceval/v1/crear-girador-natural", payload, headers)

res = conn.getresponse()
data = res.read()

print(data.decode("utf-8"))
```

```shell
curl --request POST \
  --url https://api.stg.keynua.com/deceval/v1/crear-girador-natural \
  --header 'x-api-key: YOUR-API-KEY-HERE' \
  --header 'authorization: YOUR-API-TOKEN-HERE' \
  --header 'content-type: application/json' \
  --data '{
  "girador": {
    "nombresNat_Nat": "Nombre",
    "correoElectronico": "prueba@example.com",
    "primerApellido_Nat": "Apellido 1",
    "segundoApellido_Nat": "Apellido 2",
    "numeroCelular": "2348458734",
    "estadoCivil": "soltero",
    "direccion1PersonaGrupo_PGP": "Domicilio 1",
    "telefono1PersonaGrupo_PGP": "3495852343",
    "fechaExpedicion_Nat": "2021-09-01",
    "fechaNacimiento_Nat": "2021-09-01",
    "fkIdDepartamentoExpedicion_Nat": "11",
    "fkIdCiudadExpedicion_Nat": "11001",
    "fkIdTipoDocumento": "1",
    "numeroDocumento": "523642456"
  }
}'
```

```javascript
const https = require("https");

const data = JSON.stringify({
  girador: {
    nombresNat_Nat: 'Nombre',
    correoElectronico: 'prueba@example.com',
    primerApellido_Nat: 'Apellido 1',
    segundoApellido_Nat: 'Apellido 2',
    numeroCelular: '2348458734',
    estadoCivil: 'soltero',
    direccion1PersonaGrupo_PGP: 'Domicilio 1',
    telefono1PersonaGrupo_PGP: '3495852343',
    fechaExpedicion_Nat: '2021-09-01',
    fechaNacimiento_Nat: '2021-09-01',
    fkIdDepartamentoExpedicion_Nat: '11',
    fkIdCiudadExpedicion_Nat: '11001',
    fkIdTipoDocumento: '1',
    numeroDocumento: '523642456'
  }
});

const options = {
  method: "POST",
  hostname: "api.stg.keynua.com",
  path: "/deceval/v1/crear-girador-natural",
  headers: {
    "x-api-key": "YOUR-API-KEY-HERE",
    "authorization": "YOUR-API-TOKEN-HERE",
    "content-type": "application/json",
    "content-length": data.length
  }
};

const req = https.request(options, function (res) {
  const chunks = [];

  res.on("data", function (chunk) {
    chunks.push(chunk);
  });

  res.on("end", function () {
    const body = Buffer.concat(chunks);
    console.log(body.toString());
  });
});


req.on('error', (error) => {
  console.error(error)
});

req.write(data);
req.end();
```

> Los participantes del Pagaré deben ser registrados como giradores antes de crear un proceso de firma con Deceval.

### HTTP Request

`POST /deceval/v1/crear-girador-natural`
### Headers

Key | Value
--------- | -----------
x-api-key | your-api-key
authorization | your-api-token
Content-Type | application/json

### Body

Para crear el girador, se tiene que enviar la data como un objeto JSON

Atributo | Tipo | Descripción
--------- | ----------- | -----------
nombresNat_Nat | string | Nombres
correoElectronico | string | Correo electrónico
primerApellido_Nat | string | Primer apellido
segundoApellido_Nat | string |  Segundo apellido
fkIdTipoDocumento | string | Tipo de documento. Puede tener los siguientes valores: `"1" (CEDULA DE CIUDADANIA)` , `"2" (CEDULA DE EXTRANJERIA)`
numeroDocumento | string | Número de documento
numeroCelular | string | Número de celular
estadoCivil | string | Estado civil
direccion1PersonaGrupo_PGP | string | Dirección de domicilio
telefono1PersonaGrupo_PGP | string | Teléfono
fechaNacimiento_Nat | string | Fecha de nacimiento. Formato: YYYY-MM-dd
fechaExpedicion_Nat | string | Fecha de expedición. Formato: YYYY-MM-dd
fkIdDepartamentoExpedicion_Nat | string | Departamento de expedición
fkIdCiudadExpedicion_Nat | string | Cuidad de expedición

## Consultar girador

```ruby
require 'uri'
require 'net/http'
require 'openssl'

url = URI("https://api.stg.keynua.com/deceval/v1/obtener-girador")

http = Net::HTTP.new(url.host, url.port)
http.use_ssl = true
http.verify_mode = OpenSSL::SSL::VERIFY_NONE

request = Net::HTTP::POST.new(url)
request["authorization"] = 'YOUR-API-TOKEN-HERE'
request["x-api-key"] = 'YOUR-API-KEY-HERE'
request["content-type"] = 'application/json'
request.body = "{\n    \"idClasePersona\": \"1\",\n    \"tipoDocumento\": \"1\",\n    \"numeroDocumento\": \"523642456\"\n    }"

response = http.request(request)
puts response.read_body
```

```python
import http.client

conn = http.client.HTTPSConnection("api.stg.keynua.com")

payload = "{\n    \"idClasePersona\": \"1\",\n    \"tipoDocumento\": \"1\",\n    \"numeroDocumento\": \"523642456\"\n    }"

headers = {
    'x-api-key': "YOUR-API-KEY-HERE",
    'authorization': "YOUR-API-TOKEN-HERE",
    'content-type': "application/json"
    }

conn.request("POST", "/deceval/v1/crear-girador-natural", payload, headers)

res = conn.getresponse()
data = res.read()

print(data.decode("utf-8"))
```

```shell
curl --request POST \
  --url https://api.stg.keynua.com/deceval/v1/obtener-girador \
  --header 'x-api-key: YOUR-API-KEY-HERE' \
  --header 'authorization: YOUR-API-TOKEN-HERE' \
  --header 'content-type: application/json' \
  --data '{
    "idClasePersona": "1",
    "tipoDocumento": "1",
    "numeroDocumento": "523642456",
}'
```

```javascript
const https = require("https");

const data = JSON.stringify({
    "idClasePersona": "1",
    "tipoDocumento": "1",
    "numeroDocumento": "523642456",
});

const options = {
  method: "POST",
  hostname: "api.stg.keynua.com",
  path: "deceval/v1/obtener-girador",
  headers: {
    "x-api-key": "YOUR-API-KEY-HERE",
    "authorization": "YOUR-API-TOKEN-HERE",
    "content-type": "application/json",
    "content-length": data.length
  }
};

const req = https.request(options, function (res) {
  const chunks = [];

  res.on("data", function (chunk) {
    chunks.push(chunk);
  });

  res.on("end", function () {
    const body = Buffer.concat(chunks);
    console.log(body.toString());
  });
});


req.on('error', (error) => {
  console.error(error)
});

req.write(data);
req.end();
```
### HTTP Request

`POST /deceval/v1/obtener-girador`

### Headers

Key | Value
--------- | -----------
x-api-key | your-api-key
authorization | your-api-token
Content-Type | application/json

### Body

Para obtener el girador, se tiene que enviar la data como un objeto JSON

Atributo | Tipo | Descripción
--------- | ----------- | -----------
idClasePersona | string | Tipo de girador. Puede tener los siguientes valores: `"1" (NATURAL)` , `"2" (JURIDICO)`
numeroDocumento | string | Número de documento
tipoDocumento | string | Tipo de documento. Puede tener los siguientes valores: `"1" (CEDULA DE CIUDADANIA)` , `"2" (CEDULA DE EXTRANJERIA)`

## Estructura del Pagaré

>`decevalData`

```json
{
	"flags": {
		"decevalData": {
			"promissoryNote": {
				"tipoPagare": "2",
				"numCredito": "964234",
				"fechaVencimientoFinanciero": "2021-08-13",
				"numReferencia": "985462",
				"numPagareEntidad": "642345",
				"creditoReembolsableEn": 2,
				"valorPesosDesembolso": 10000,
				"valorPesosDesembolsoLetras": "DIEZ MIL",
				"otorganteNumId": "444332323",
				"otorganteTipoId": "1",
				"apoderadoNumId": "754345789",
				"apoderadoTipoId": "1",
				"listaCodeudoresAvalistasPagare": [
					{
						"giradorNumId": "048918289",
						"idRol": "6",
						"giradorTipoId": "1"
					},
					{
						"giradorNumId": "453456345",
						"idRol": 7,
						"giradorTipoId": "1"
					}
				],
				"ciudadCreacion": "11001",
				"deptoCreacion": "11",
				"paisCreacion": "CO"
			}
		}
  	}
}
```

> `users`

```json
{
	"users": [
		{
			"groups": [ "signers" ],
			"prefilledItems": [
				{
					"target": "documentNumber",
					"value": { "text": "444332323" }
				}
			],
			"name": "Nombres y Apellidos 1",
			"email": "correo1@ejemplo.com"
		},
		{
			"groups": [ "signers" ],
			"prefilledItems": [
				{
					"target": "documentNumber",
					"value": { "text": "754345789" }
				}
			],
			"name": "Nombres y Apellidos 2",
			"email": "correo2@ejemplo.com"
		},
		{
			"groups": [ "signers" ],
			"prefilledItems": [
				{
					"target": "documentNumber",
					"value": { "text": "048918289" }
				}
			],
			"name": "Nombres y Apellidos 3",
			"email": "correo3@ejemplo.com"
		},
		{
			"groups": [ "signers" ],
			"prefilledItems": [
				{
					"target": "documentNumber",
					"value": { "text": "453456345" }
				}
			],
			"name": "Nombres y Apellidos 4",
			"email": "correo4@ejemplo.com"
		}
  	]
}
```

### promissoryNote:
Detalle del pagaré. El elemento está compuesto por:

Atributo | Tipo | Descripción
--------- | ----------- | -----------
tipoPagare | string | Tipo de Pagaré. Puede tener los siguientes valores: `"1" (Diligenciado)` , `"2" (En blanco con carta de instrucciones)`.
numCredito | string | Número de crédito
fechaVencimientoFinanciero | string | Fecha de vencimiento. Formato: YYYY-MM-dd
numReferencia | string | Número de referencia
numPagareEntidad | string | Número del Pagaré de la entidad
creditoReembolsableEn | integer | Indica el tipo de moneda del desembolso. Puede tener los siguientes valores: `1 (EnURV)` , `2 (En Pesos)` , `3 (En Dólares)` , 4 `(Otros)`
valorPesosDesembolso | integer | Valor de desembolso
valorPesosDesembolsoLetras | string | Valor de desembolso representado en texto
otorganteTipoId | string | Tipo de documento del apoderado.  Puede tener los siguientes valores: `"1" (CEDULA DE CIUDADANIA)` , `"2" (CEDULA DE EXTRANJERIA)`.
otorganteNumId | string | Número de documento del otorgante
apoderadoTipoId | string | Tipo de documento del apoderado.  Puede tener los siguientes valores: `"1" (CEDULA DE CIUDADANIA)` , `"2" (CEDULA DE EXTRANJERIA)`.
apoderadoNumId | string | Número de documento del apoderado
ciudadCreacion | string | Cuidad de creacion del Pagaré
deptoCreacion | string | Departamento de creación del Pagaré
paisCreacion | string | Pais de creación del Pagaré
listaCodeudoresAvalistasPagare | [CodeudoresAvalistas[]](#CodeudoresAvalistas) | Lista de codeudores y avalistas

### CodeudoresAvalistas
El codeudor o avalista del pagaré. El elemento está compuesto por:

Atributo | Tipo | Descripción
--------- | ----------- | -----------
giradorTipoId | string | Tipo de documento del apoderado.  Puede tener los siguientes valores: `"1" (CEDULA DE CIUDADANIA)` , `"2" (CEDULA DE EXTRANJERIA)`.
idRol | string | Rol del participante. Puede tener los siguientes valores: `"6" (Codeudor)` , `"7" (Avalista)`
giradorNumId | string | Nùmero de documento del participante

# Verificación de identidad

Permite crear, listar y obtener verificaciones de identidad.

## Integridad del documento de identidad

La integridad documental evalúa las imágenes capturadas del documento de identidad para detectar posibles alteraciones o el uso de copias impresas o mostradas en una pantalla. Complementa el OCR, la comparación facial y la prueba de vida; no los reemplaza ni constituye una garantía absoluta de autenticidad.

### Activación y herencia

El atributo `idDocumentIntegrity` es un booleano opcional:

Valor | Comportamiento
--------- | -----------
`true` | Solicita la evaluación de integridad en una captura documental compatible.
`false` | La desactiva explícitamente, aunque esté activada en la configuración heredada.
Omitido | Hereda la configuración correspondiente. Si no existe ninguna configuración, queda desactivada.

Envía booleanos JSON, no strings como `"true"` o `"false"`, números ni `null`.

Desactivar la integridad no desactiva el OCR, el liveness ni las demás validaciones configuradas en el flujo.

Contexto | Dónde configurarlo
--------- | -----------
[Crear una identificación](#crear-verificacion-de-identidad) | `idDocumentIntegrity` en el body de `PUT /identity-verification/v1`. Tiene prioridad sobre la configuración de la organización.
[Crear un contrato](#flags-del-contrato) | `flags.idDocumentIntegrity` en el body de creación del contrato.
[Template dinámico de contrato](#grupos) | `idDocumentIntegrity` dentro del grupo `signers`, en `templateOptions.stages[].groups[]`.

Para contratos, la prioridad es: configuración específica del item o grupo, luego flag del contrato, luego configuración de la organización y finalmente `false`. El flag enviado al crear el contrato prevalece sobre el flag definido en el template. El valor heredado de la organización se fija al crear el contrato; cambiar después la organización no reconfigura los contratos existentes.

Ejemplo parcial del body de creación de un contrato: la integridad está activada por defecto en el contrato, pero desactivada explícitamente para el grupo `signers`. Debe combinarse con los demás campos requeridos para crear el contrato.

```json
{
  "flags": {
    "idDocumentIntegrity": true
  },
  "templateOptions": {
    "stages": [
      {
        "groups": [
          {
            "name": "signers",
            "type": "signers",
            "documentType": "pe-dni",
            "documentSides": "both",
            "liveness3D": true,
            "idDocumentIntegrity": false
          }
        ]
      }
    ]
  }
}
```

### Compatibilidad y resultado

`idDocumentIntegrity` no habilita por sí solo la captura del documento ni la prueba de vida. El flujo debe incluir captura documental y utilizar procesamiento compatible con integridad. No debe asumirse que el atributo incorpora esta evaluación a cualquier flujo histórico o a una captura de fotos independiente. Confirma con Keynua la disponibilidad en el ambiente y template de tu integración.

En identificaciones, `documentSide` utiliza `front` o `both` para la selección explícita de lados. En los grupos de contratos, el atributo se llama `documentSides` y el anverso se indica con `frontal`, no con `front`. Consulta el [ejemplo de identificación con integridad](#ejemplo-de-identificacion-con-integridad-documental).

La creación de la transacción configura el flujo, pero no evalúa todavía las imágenes. La evaluación se procesa después de capturarlas y enviarlas. Consulta el estado y el valor público del item `livenessinput` mediante la API o los webhooks existentes; el estado `success` del item indica que sus validaciones finalizaron correctamente, no que se haya aprobado todo el contrato o identificación.

Un liveness aprobado puede coexistir con un rechazo del documento. Los [errores de livenessinput](#livenessinput) describen el resultado público y las capturas que el flujo puede pedir nuevamente. El detalle de la evaluación, los scores de integridad y las respuestas del modelo no se incluyen en el valor público del item.

## Propiedades de una verificación de identidad

```json
{
  "userRealName": "JOHN, DOE",
  "status": "done",
  "finishedAt": "2021-04-26T23:03:50.272Z",
  "language": "es",
  "reference": "123456789",
  "expirationInHours": 0,
  "startedAt": "2021-04-26T23:02:08.500Z",
  "contractId": "6afe9bb0-a6e3-11eb-9a2c-11fc3348624ae1",
  "documentNumber": "123456789",
  "id": "88b93325-82c4-40aa-9606-f49c757382ae",
  "accountId": "48101c38-f770-4ea8-88ab-258e672d88bd",
  "userEmail": "user_email@gmail.com",
  "countryCode": "pe",
  "userToken": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9...ZlOWJiMC1hNmUzLTExZWItOWEyYy0xMWZjMzM0ODYyNGFlMS",
  "createdAt": "2021-04-26T23:02:02.309Z",
  "accountEmail": "user@keynua.com",
  "organizationId": "48101c38-f770-4ea8-88ab-258e672d88bd",
  "updatedAt": "2021-05-18T22:40:05.851Z",
  "userFullName": null,
  "accountName": "Patrick Star",
  "timezone": "America/Lima",
  "title": "Identification 123456789",
  "labels": [
    {
      "id": "11111111-1111-1111-1111-111111111111",
      "name": "Legal",
      "color": "#E5534B"
    }
  ],
  "userIdInfo": {
	"type": "pe-id",
	"idNumber": "12345678",
	"verificationDigit": "9",
	"names": "Juan",
	"lastName": "Perez Alvarez",
	"birthDate": "1992-11-20",
	"expirationDate": "2026-03-17"
	"address": "Some address"
  },
  "items": ContractItem[]
}
```

Atributo | Tipo | Opcional | Descripción
--------- | ----------- | ----------- | -----------
userRealName | string | No | Nombre completo del usuario
status | string | No | `pending`, `pending_input`, `pending_approval`, `working`, `error`, `done`, `deleted`, `max_attempts`, o `expired`
finishedAt | string | Sí | Fecha y hora de finalización en formato ISO
language | string | No | Lenguaje con el cual se completará el proceso de identificación
reference | string | Sí | Campo libre. Útil para realizar búsquedas.
expirationInHours | string | Sí | En cuantas horas luego de la creación, la verificación expirará. `0` no expira.
startedAt | string | Sí | Fecha y hora en formato ISO del momento en que la verificación está lista para ser completada.
contractId | string | No | Id interno
documentNumber | string | No | Número de documento nacional de identificación
id | string | No | Identificador único de la verificación
accountId | string | No | Id de la cuenta que creó la verificación
userEmail | string | Sí | Email del verificante en el cual recibirá el link de inicio del proceso
userPhone | string | Sí | Teléfono celular del verificante en el cual recibirá el link de inicio del proceso
countryCode | string | No | Código del país en el que se realiza la verificación
userToken | string | No | Token con el cual se puede armar el link donde se realizará la verificación. Por ejemplo: `https://sign.keynua.com/index.html?token={token}`
createdAt | string | No | Fecha y hora de creación en formato ISO
accountEmail | string | No | Email de la cuenta que creó la verificación
organizationId | string | Sí | Id de la organización en la que se creó la verificación
updatedAt | string | No | Última fecha y hora en formato ISO en la que se realizó alguna modificación
userFullName | string | Sí | Nombre completo de la persona
accountName | string | No | Nombre de la cuenta que creó la verificación
timezone | string | No | Huso horario  utilizado en notificaciones y mensajes
title | string | No | Título de la verificación
userIdInfo | string | Sí | Información de identidad del firmante. Esta información se devolverá solamente cuando la Identificación haya finalizado y de momento **solo aplica para las Identificaciones Peruanas**. Toda información referente a la dirección y ubigeo, se devolverá solamente si el usuario también envía la parte trasera del DNI. Con ID Perú, solo trae `type: "pe-id"`, el DNI confirmado en `idNumber` y el nombre que devuelve RENIEC en `names`. Apellidos, fecha de nacimiento, vigencia y dirección vienen en `null`. La dirección que lee el OCR en un escaneo 3D no llega en este campo, sino en `ocrData` del item, como en [OCR y Prueba de vida 3D](#ocr-y-prueba-de-vida-3d).
items | [ContractItem](#items-del-contrato)[] | No | Lista de pasos que sigue la verificación.
idDocumentIntegrity | boolean | Sí | Configuración explícita solicitada al crear la identificación, cuando se envió. No es un resultado de validación. Si se omitió, puede estar ausente aunque el flujo herede integridad de la organización; su ausencia no equivale a `false`.
labels | array | Sí | [Etiquetas](#etiquetas) asignadas al crearla. Cada elemento es un snapshot `{ id, name, color }`. Si no hay etiquetas, el campo no aparece. El listado no lo devuelve.

## Crear verificación de identidad

```shell
curl --location --request PUT 'https://api.keynua.com/identity-verification/v1' \
  --header 'x-api-key: YOUR-API-KEY-HERE' \
  --header 'authorization: YOUR-API-TOKEN-HERE' \
  --header 'Content-Type: application/json' \
  --data-raw '{
    "documentNumber": "12345678",
    "userPhone": "51123456789",
    "userFullName": "Patrick Star",
    "title": "Identification 12345678",
    "type": "video",
    "documentType": "pe-dni",
    "disableInitialNotification": false
  }'
```

```ruby
require "uri"
require "net/http"
require "json"

url = URI("https://api.keynua.com/identity-verification/v1")

https = Net::HTTP.new(url.host, url.port)
https.use_ssl = true

request = Net::HTTP::Put.new(url)
request["x-api-key"] = 'YOUR-API-KEY-HERE'
request["authorization"] = 'YOUR-API-TOKEN-HERE'
request["Content-Type"] = "application/json"
request.body = JSON.generate({
  documentNumber: "12345678",
  userPhone: "51123456789",
  userFullName: "Patrick Star",
  title: "Identification 12345678",
  type: "video",
  documentType: "pe-dni",
  disableInitialNotification: false
})

response = https.request(request)
puts response.read_body
```

```python
import http.client
import json

conn = http.client.HTTPSConnection("api.keynua.com")
payload = json.dumps({
    "documentNumber": "12345678",
    "userPhone": "51123456789",
    "userFullName": "Patrick Star",
    "title": "Identification 12345678",
    "type": "video",
    "documentType": "pe-dni",
    "disableInitialNotification": False,
})
headers = {
  'x-api-key': "YOUR-API-KEY-HERE",
  'authorization': "YOUR-API-TOKEN-HERE",
  'Content-Type': 'application/json'
}
conn.request("PUT", "/identity-verification/v1", payload, headers)
res = conn.getresponse()
data = res.read()
print(data.decode("utf-8"))
```

```javascript
const http = require("https");

const options = {
  "method": "PUT",
  "hostname": "api.keynua.com",
  "path": "/identity-verification/v1",
  "headers": {
    "x-api-key": "YOUR-API-KEY-HERE",
    "authorization": "YOUR-API-TOKEN-HERE",
    "Content-Type": "application/json"
  }
};

const req = http.request(options, function (res) {
  const chunks = [];

  res.on("data", function (chunk) {
    chunks.push(chunk);
  });

  res.on("end", function () {
    const body = Buffer.concat(chunks);
    console.log(body.toString());
  });
});

var postData = JSON.stringify({
    "documentNumber": "12345678",
    "userPhone": "51123456789",
    "userFullName": "Patrick Star",
    "title": "Identification 12345678",
    "type": "video",
    "documentType": "pe-dni",
    "disableInitialNotification": false
});

req.write(postData);

req.end();
```

> Si la plantilla fue creada satisfactoriamente, el API retorna un Json estructurado como aparece en la sección de [verificación de identidad](#propiedades-de-una-verificacion-de-identidad).

```json
{
  "userRealName": "JOHN, DOE",
  "status": "done",
  "finishedAt": "2021-04-26T23:03:50.272Z",
  "language": "es",
  "reference": "123456789",
  "expirationInHours": 0,
  "startedAt": "2021-04-26T23:02:08.500Z",
  "contractId": "6afe9bb0-a6e3-11eb-9a2c-11fc3348624ae1",
  "documentNumber": "123456789",
  "id": "88b93325-82c4-40aa-9606-f49c757382ae",
  "accountId": "48101c38-f770-4ea8-88ab-258e672d88bd",
  "userEmail": "user_email@gmail.com",
  "countryCode": "pe",
  "userToken": "eyJ0eXAiOiJKV...9TstTqlChryW4mZGyAgHE9Y",
  "createdAt": "2021-04-26T23:02:02.309Z",
  "accountEmail": "account_email@keynua.com",
  "organizationId": "48101c38-f770-4ea8-88ab-258e672d88bd",
  "updatedAt": "2021-05-19T20:55:48.186Z",
  "userFullName": null,
  "accountName": "Patrick Star",
  "timezone": "America/Lima",
  "title": "Identification 123456789",
  "labels": [
    {
      "id": "11111111-1111-1111-1111-111111111111",
      "name": "Legal",
      "color": "#E5534B"
    }
  ],
  "items": [
    {
      "id": 0,
      "version": 1,
      "state": "success",
      "userId": 0,
      "reference": "signersemail",
      "title": "Invitación de inicio de firma",
      "type": "usernotifier",
      "stageIndex": 0,
      "value": {},
      "allowsManualUpdate": false,
      "allowsRetry": false,
      "hideOnWebApp": false
    },
    {
      "id": 1,
      "version": 1,
      "state": "success",
      "userId": 0,
      "reference": "terms",
      "title": "Aceptación de Términos",
      "type": "terms",
      "stageIndex": 0,
      "value": {
        "termsAndConditionsUrl": "https://www.keynua.com/legal/terms-and-conditions/",
        "privacypolicyUrl": "https://www.keynua.com/legal/privacy-policy/",
        "viewedAt": "2021-04-26T23:03:13.928Z"
      },
      "allowsManualUpdate": false,
      "allowsRetry": false,
      "hideOnWebApp": false
    },
    ...
  ]
}
```

### HTTP Request

`PUT /identity-verification/v1`

### Headers

Key | Value
--------- | -----------
x-api-key | your-api-key
Authorization | your-api-token

### Request body

Nombre | Tipo | Opcional | Descripción
--------- | ----------- | ----------- | -----------
title | string | No | Nombre que se le quiera dar a la verificación
documentNumber | string | No | Número de documento nacional de identificación de la persona
documentType | string | No | Tipo de documento nacional. Por ahora soportamos `ch-cedula`, `br-denatran`, `cl-cedula`, `co-cedula`, `mx-ife`, `pe-ce`, `pe-dni`, `pe-dni-ce`, `sv-dui`, `pa-id`, `br-id`,`ar-id`, `bo-id`, `cr-id`, `cu-id`, `ec-id`, `gt-id`, `hn-id`, `ni-id`, `pr-id`, `py-id`, `do-id`, `us-id`,`uy-id` y `ve-id`.
userFullName | string | Sí | Nombre completo de la persona
userEmail | string | Sí | Email de la persona. Si se envía, no enviar el campo `userPhone` también.
userPhone | string | Sí | Teléfono celular de la persona. Si se envía, no enviar el campo `userEmail` también.
reference | string | Sí | Campo útil para realizar búsquedas entre verificaciones creadas
type | string | Sí | `selfie`, `video`, `smile`, `liveness` o `idperu`. `selfie` solo pide un selfie y valida esa imagen con RENIEC. `video` además de lo anterior, solicita que se grabe un video diciendo un código de 6 dígitos, y realiza una prueba de vida utilizando el video. `smile` solicita que se grabe un video sonriendo, y realiza una prueba de vida utilizando el video (BETA). `liveness` realiza una prueba de vida 3D. `idperu` solo verifica la identidad con ID Perú, la app de RENIEC: la persona valida su rostro en la app, sin foto del documento ni prueba de vida. Con `idperu`, `documentNumber` debe ser un DNI peruano de 8 dígitos. No hace falta enviar `documentType`. Ver el [ejemplo](#ejemplo-de-identificacion-con-id-peru).
disableInitialNotification | boolean | Sí | Opción para desactivar la notificación inicial que se envía a la persona.
documentSide | `front` o `both` | Sí | SOLO PARA DNI DE PERÚ. Opción para indicar qué lados del DNI validar. Si no es enviado, Keynua puede pedir la foto frontal del DNI.
documentScanVersion | number | Sí | La versión de escaneo del documento puede ser `1` para escaneo simple o `2` para escaneo 3D.
countries | array | Sí | Indica los países cuyos documentos de identidad son aceptados. Solo disponible para OCR 3D. Los valores permitidos deben cumplir con la convención **ISO 3166-1 alpha-3**.
idTypes | array | Sí | Indica los tipos de documentos aceptados. Solo disponible para OCR 3D. Los valores permitidos son: `ID Card`, `Driver License`, `Passport`.
language | string | Sí | Lenguaje con el cual se creará el proceso de identificación
accountName | string | Sí | Nombre de cuenta que se usará al crear el proceso de identificación. De no ser enviado, se usará el nombre de la cuenta que está creando la identificación.
addressMatchScore | number | Sí | Porcentaje de coincidencia (0-100) requerido entre la dirección extraída del documento escaneado y la obtenida de Reniec
livenessLightChallenge | boolean | Sí | Activa (`true`) o desactiva (`false`) el reto de luces en la prueba de vida 3D. El valor enviado tiene prioridad sobre la configuración de la organización; si no se envía, se usa la configuración de la organización. Solo tiene efecto en verificaciones con prueba de vida 3D
idDocumentIntegrity | boolean | Sí | Activa (`true`) o desactiva (`false`) la [integridad del documento de identidad](#integridad-del-documento-de-identidad). El valor enviado tiene prioridad sobre la configuración de la organización; si se omite, la hereda y, si no existe configuración, queda desactivada. Requiere captura documental y procesamiento compatibles; no agrega captura ni liveness por sí solo. No acepta strings, números ni `null`.
labelIds | array | Sí | Ids de [etiquetas](#etiquetas) activas de la organización. El campo es un arreglo para poder aceptar más adelante; hoy solo se acepta un id. Si se omite o se envía vacío, la identificación queda sin etiqueta. Dos ids responden `InvalidInput`. La respuesta trae el snapshot en `labels`, no este arreglo.
reniecIdaas | boolean | Sí | SOLO PARA DNI DE PERÚ (`pe-dni`). Si es `true`, la identidad se verifica con ID Perú, la app de RENIEC, en lugar de la consulta a RENIEC. La persona necesita la app ID Perú en su celular. Se usa con `type` `selfie`, `video` o `liveness`. Con `selfie` o `video` es obligatorio enviar `documentSide`. No se combina con `type: "idperu"`.

### Combinaciones no soportadas por defecto

Por ahora los paises que soportamos para `selfie` y `video` son `sv-dui`, `mx-ife`, `cl-cedula`, `pe-dni`, `br-denatran` y `co-cedula`. En caso se cree una identificación con `selfie` o `video` con algún país que no esté en esta lista, automáticamente se considerará el documento como `global`. La lista completa sí está soportada con el type `liveness`.

### Ejemplo de identificación con ID Perú

Este ejemplo crea una identificación que solo verifica a la persona con ID Perú, la app de RENIEC. La persona ve su DNI ya cargado, abre ID Perú y valida su rostro en la app. No sube foto del documento ni hace prueba de vida.

Con `type: "idperu"`, Keynua no envía el enlace por correo ni por SMS. Arma el enlace con el `userToken` de la respuesta, `https://sign.keynua.com/index.html?token={userToken}`, y hazlo llegar a la persona.

Al terminar, `userIdInfo` trae `type: "pe-id"`, el DNI confirmado en `idNumber` y el nombre que devuelve RENIEC en `names`. ID Perú no entrega apellidos, fecha de nacimiento, vigencia ni dirección, así que esos campos vienen en `null`.

```shell
curl --location --request PUT 'https://api.keynua.com/identity-verification/v1' \
  --header 'x-api-key: YOUR-API-KEY-HERE' \
  --header 'authorization: YOUR-API-TOKEN-HERE' \
  --header 'Content-Type: application/json' \
  --data-raw '{
    "title": "Identification with ID Peru",
    "documentNumber": "12345678",
    "type": "idperu",
    "userEmail": "user_email@gmail.com"
  }'
```

```ruby
require "uri"
require "net/http"
require "json"

url = URI("https://api.keynua.com/identity-verification/v1")
https = Net::HTTP.new(url.host, url.port)
https.use_ssl = true

request = Net::HTTP::Put.new(url)
request["x-api-key"] = "YOUR-API-KEY-HERE"
request["authorization"] = "YOUR-API-TOKEN-HERE"
request["Content-Type"] = "application/json"
request.body = JSON.generate({
  title: "Identification with ID Peru",
  documentNumber: "12345678",
  type: "idperu",
  userEmail: "user_email@gmail.com"
})

response = https.request(request)
puts response.read_body
```

```python
import http.client
import json

conn = http.client.HTTPSConnection("api.keynua.com")
payload = json.dumps({
    "title": "Identification with ID Peru",
    "documentNumber": "12345678",
    "type": "idperu",
    "userEmail": "user_email@gmail.com",
})
headers = {
    "x-api-key": "YOUR-API-KEY-HERE",
    "authorization": "YOUR-API-TOKEN-HERE",
    "Content-Type": "application/json",
}
conn.request("PUT", "/identity-verification/v1", payload, headers)
res = conn.getresponse()
print(res.read().decode("utf-8"))
```

```javascript
const https = require("https");

const options = {
  method: "PUT",
  hostname: "api.keynua.com",
  path: "/identity-verification/v1",
  headers: {
    "x-api-key": "YOUR-API-KEY-HERE",
    authorization: "YOUR-API-TOKEN-HERE",
    "Content-Type": "application/json"
  }
};

const payload = JSON.stringify({
  title: "Identification with ID Peru",
  documentNumber: "12345678",
  type: "idperu",
  userEmail: "user_email@gmail.com"
});

const req = https.request(options, function (res) {
  const chunks = [];
  res.on("data", (chunk) => chunks.push(chunk));
  res.on("end", () => console.log(Buffer.concat(chunks).toString()));
});
req.on("error", (error) => console.error(error));
req.end(payload);
```

### Ejemplo de identificación con integridad documental

Este ejemplo crea una identificación con liveness, captura del anverso y reverso del DNI peruano, e integridad documental activada. Requiere que el ambiente tenga habilitado el procesamiento compatible descrito en [Integridad del documento de identidad](#integridad-del-documento-de-identidad). La respuesta de creación no es el resultado de la evaluación de las imágenes.

```shell
curl --location --request PUT 'https://api.keynua.com/identity-verification/v1' \
  --header 'x-api-key: YOUR-API-KEY-HERE' \
  --header 'authorization: YOUR-API-TOKEN-HERE' \
  --header 'Content-Type: application/json' \
  --data-raw '{
    "title": "Identification with document integrity",
    "documentNumber": "12345678",
    "documentType": "pe-dni",
    "type": "liveness",
    "documentScanVersion": 2,
    "documentSide": "both",
    "idDocumentIntegrity": true
  }'
```

```ruby
require "uri"
require "net/http"
require "json"

url = URI("https://api.keynua.com/identity-verification/v1")
https = Net::HTTP.new(url.host, url.port)
https.use_ssl = true

request = Net::HTTP::Put.new(url)
request["x-api-key"] = "YOUR-API-KEY-HERE"
request["authorization"] = "YOUR-API-TOKEN-HERE"
request["Content-Type"] = "application/json"
request.body = JSON.generate({
  title: "Identification with document integrity",
  documentNumber: "12345678",
  documentType: "pe-dni",
  type: "liveness",
  documentScanVersion: 2,
  documentSide: "both",
  idDocumentIntegrity: true
})

response = https.request(request)
puts response.read_body
```

```python
import http.client
import json

conn = http.client.HTTPSConnection("api.keynua.com")
payload = json.dumps({
    "title": "Identification with document integrity",
    "documentNumber": "12345678",
    "documentType": "pe-dni",
    "type": "liveness",
    "documentScanVersion": 2,
    "documentSide": "both",
    "idDocumentIntegrity": True,
})
headers = {
    "x-api-key": "YOUR-API-KEY-HERE",
    "authorization": "YOUR-API-TOKEN-HERE",
    "Content-Type": "application/json",
}
conn.request("PUT", "/identity-verification/v1", payload, headers)
res = conn.getresponse()
print(res.read().decode("utf-8"))
```

```javascript
const https = require("https");

const options = {
  method: "PUT",
  hostname: "api.keynua.com",
  path: "/identity-verification/v1",
  headers: {
    "x-api-key": "YOUR-API-KEY-HERE",
    authorization: "YOUR-API-TOKEN-HERE",
    "Content-Type": "application/json"
  }
};

const payload = JSON.stringify({
  title: "Identification with document integrity",
  documentNumber: "12345678",
  documentType: "pe-dni",
  type: "liveness",
  documentScanVersion: 2,
  documentSide: "both",
  idDocumentIntegrity: true
});

const req = https.request(options, function (res) {
  const chunks = [];
  res.on("data", (chunk) => chunks.push(chunk));
  res.on("end", () => console.log(Buffer.concat(chunks).toString()));
});
req.on("error", (error) => console.error(error));
req.end(payload);
```

### Response body

[IdentityVerification](#propiedades-de-una-verificacion-de-identidad)

## Listar verificaciones de identidad

```shell
curl --location --request GET 'https://api.keynua.com/identity-verification/v1/list' \
  --header 'x-api-key: YOUR-API-KEY-HERE' \
  --header 'authorization: YOUR-API-TOKEN-HERE'
```

```ruby
require "uri"
require "net/http"

url = URI("https://api.keynua.com/identity-verification/v1/list")

https = Net::HTTP.new(url.host, url.port)
https.use_ssl = true

request = Net::HTTP::Get.new(url)
request["x-api-key"] = 'YOUR-API-KEY-HERE'
request["authorization"] = 'YOUR-API-TOKEN-HERE'

response = https.request(request)
puts response.read_body
```

```python
import http.client

conn = http.client.HTTPSConnection("api.keynua.com")
headers = {
  'x-api-key': "YOUR-API-KEY-HERE",
  'authorization': "YOUR-API-TOKEN-HERE",
}
conn.request("GET", "/identity-verification/v1/list", None, headers)
res = conn.getresponse()
data = res.read()
print(data.decode("utf-8"))
```

```javascript
const http = require("https");

const options = {
  "method": "GET",
  "hostname": "api.keynua.com",
  "path": "/identity-verification/v1/list",
  "headers": {
    "x-api-key": "YOUR-API-KEY-HERE",
    "authorization": "YOUR-API-TOKEN-HERE"
  }
};

const req = http.request(options, function (res) {
  const chunks = [];

  res.on("data", function (chunk) {
    chunks.push(chunk);
  });

  res.on("end", function () {
    const body = Buffer.concat(chunks);
    console.log(body.toString());
  });
});

req.end();
```

> Response

```json
{
  "items": [
    {
      "id": "88b93325-82c4-40aa-9606-f49c757382ae",
      "status": "done",
      "accountEmail": "user@keynua.com",
      "createdAt": "2021-04-26T23:02:02.309Z",
      "documentNumber": "12345678",
      "title": "Identification 70671142",
      "userEmail": "user_email@gmail.com"
    },
    {
      "id": "565b0132-ef7d-4a27-aa8c-f0f96a2d74b1",
      "status": "done",
      "accountEmail": "user@keynua.com",
      "createdAt": "2021-04-24T00:10:50.237Z",
      "documentNumber": "12345678",
      "title": "Identification 123456789",
      "userPhone": "51123456789"
    }
  ],
  "next": "eyJhY2NvdW50SWQi...jIwMjEtMDQtMjRUMDA6MTA6NTAuMjM3WiJ9"
}
```

Permite obtener una lista de verificaciones de identidad creadas. Este listado, tanto `list` como `list-org`, no incluye `labels`. Para ver las [etiquetas](#etiquetas) consulta una verificación por su id.

### HTTP Request

`GET /identity-verification/v1/list` obtiene las de tu cuenta

`GET /identity-verification/v1/list-org` obtiene las de tu organización

### Headers

Key | Value
--------- | -----------
x-api-key | your-api-key
Authorization | your-api-token

### Search params

Nombre | Tipo | Opcional | Descripción
--------- | ----------- | ----------- | -----------
startKey | string | Sí | Sirve para obtener la siguiente porción de items en la lista. Recibe el valor de `next` que se obtiene en la respuesta.
startDate | string | Sí | Enviar necesariamente junto con `endDate` para listar las verificaciones dentro de un rango de fechas. Debe estar en formato ISO.
endDate | string | Sí | Enviar necesariamente junto con `startDate` para listar las verificaciones dentro de un rango de fechas. Debe estar en formato ISO.
limit | number | Sí | La cantidad máxima de items que el api debe devolver. Si no se envía, el api devuelve alrededor de 1 MB de datos.
expanded | boolean | Sí | `true` si se quiere más detalle en cada item de la lista.

### Response body

Nombre | Tipo | Descripción
--------- | ----------- | -----------
items | [VerificationItem](#response-body-verificationitem)[] | Lista de verificaciones
next | string | `Opcional` Envía este valor en `startKey` para obtener la siguiente porción de la lista. Si no se encuentra en la respuesta, entonces no quedan más items en la lista.

### Response body VerificationItem

Nombre | Tipo | Requiere expanded | Descripción
--------- | ----------- | ----------- | -----------
id | string | No | Identificador único de la verificación
status | string | No | `pending`, `pending_input`, `pending_approval`, `working`, `error`, `done`, `deleted`, o `expired`
accountEmail | string | No | Email de la cuenta que creó la verificación
createdAt | string | No | Fecha y hora de creación en formato ISO
documentNumber | string | No | Número de documento
title | string | No | Título de la verificación
userEmail | string | No | `Opcional` Email del verificante en el cual recibirá el link de inicio del proceso
userPhone | string | No | `Opcional` Teléfono celular del verificante en el cual recibirá el link de inicio del proceso
accountId | string | Sí | Id de la cuenta que creó la verificación
organizationId | string | Sí | Id de la organización en la que se creó la verificación
countryCode | string | Sí | Código del país en el que realiza la verificación
language | string | Sí | Lenguaje con el cual se completará el proceso de identificación
expirationInHours | string | Sí | En cuantas horas luego de la creación la verificación expirará. `0` no expira.
startedAt | string | Sí | Fecha y hora en formato ISO del momento en que el verificante ingresa todos sus datos
userFullName | string | Sí | Nombre completo de la persona
accountName | string | Sí | Nombre de la cuenta que creó la verificación

## Obtener verificación de identidad

```shell
curl --location --request GET 'https://api.keynua.com/identity-verification/v1/{verification_id}' \
  --header 'x-api-key: YOUR-API-KEY-HERE' \
  --header 'authorization: YOUR-API-TOKEN-HERE'
```

```ruby
require "uri"
require "net/http"

url = URI("https://api.keynua.com/identity-verification/v1/{verification_id}")

https = Net::HTTP.new(url.host, url.port)
https.use_ssl = true

request = Net::HTTP::Get.new(url)
request["x-api-key"] = 'YOUR-API-KEY-HERE'
request["authorization"] = 'YOUR-API-TOKEN-HERE'

response = https.request(request)
puts response.read_body
```

```python
import http.client

conn = http.client.HTTPSConnection("api.keynua.com")
headers = {
  'x-api-key': "YOUR-API-KEY-HERE",
  'authorization': "YOUR-API-TOKEN-HERE",
}
conn.request("GET", "/identity-verification/v1/{verification_id}", None, headers)
res = conn.getresponse()
data = res.read()
print(data.decode("utf-8"))
```

```javascript
const http = require("https");

const options = {
  "method": "GET",
  "hostname": "api.keynua.com",
  "path": "/identity-verification/v1/{verification_id}",
  "headers": {
    "x-api-key": "YOUR-API-KEY-HERE",
    "authorization": "YOUR-API-TOKEN-HERE"
  }
};

const req = http.request(options, function (res) {
  const chunks = [];

  res.on("data", function (chunk) {
    chunks.push(chunk);
  });

  res.on("end", function () {
    const body = Buffer.concat(chunks);
    console.log(body.toString());
  });
});

req.end();
```

> Si la plantilla fue obtenida satisfactoriamente, el API retorna un Json estructurado como aparece en la sección de [verificación de identidad](#propiedades-de-una-verificacion-de-identidad).

```json
{
  "userRealName": "JOHN, DOE",
  "status": "done",
  "finishedAt": "2021-04-26T23:03:50.272Z",
  "language": "es",
  "reference": "123456789",
  "expirationInHours": 0,
  "startedAt": "2021-04-26T23:02:08.500Z",
  "contractId": "6afe9bb0-a6e3-11eb-9a2c-11fc3348624ae1",
  "documentNumber": "123456789",
  "id": "88b93325-82c4-40aa-9606-f49c757382ae",
  "accountId": "48101c38-f770-4ea8-88ab-258e672d88bd",
  "userEmail": "user_email@gmail.com",
  "countryCode": "pe",
  "userToken": "eyJ0eXAiOiJKV...9TstTqlChryW4mZGyAgHE9Y",
  "createdAt": "2021-04-26T23:02:02.309Z",
  "accountEmail": "account_email@keynua.com",
  "organizationId": "48101c38-f770-4ea8-88ab-258e672d88bd",
  "updatedAt": "2021-05-19T20:55:48.186Z",
  "userFullName": null,
  "accountName": "Patrick Star",
  "timezone": "America/Lima",
  "title": "Identification 123456789",
  "labels": [
    {
      "id": "11111111-1111-1111-1111-111111111111",
      "name": "Legal",
      "color": "#E5534B"
    }
  ],
  "userIdInfo": {
	"type": "pe-id",
	"idNumber": "12345678",
	"verificationDigit": "9",
	"names": "Juan",
	"lastName": "Perez Alvarez",
	"birthDate": "1992-11-20",
	"expirationDate": "2026-03-17"
	"address": "Some address",
  },
  "items": [
    {
      "id": 0,
      "version": 1,
      "state": "success",
      "userId": 0,
      "reference": "signersemail",
      "title": "Invitación de inicio de firma",
      "type": "usernotifier",
      "stageIndex": 0,
      "value": {},
      "allowsManualUpdate": false,
      "allowsRetry": false,
      "hideOnWebApp": false
    },
    {
      "id": 1,
      "version": 1,
      "state": "success",
      "userId": 0,
      "reference": "terms",
      "title": "Aceptación de Términos",
      "type": "terms",
      "stageIndex": 0,
      "value": {
        "termsAndConditionsUrl": "https://www.keynua.com/legal/terms-and-conditions/",
        "privacypolicyUrl": "https://www.keynua.com/legal/privacy-policy/",
        "viewedAt": "2021-04-26T23:03:13.928Z"
      },
      "allowsManualUpdate": false,
      "allowsRetry": false,
      "hideOnWebApp": false
    },
    ...
  ]
}
```

Permite obtener una verificación de identidad

### HTTP Request

`GET /identity-verification/v1/{verification_id}`

### Headers

Key | Value
--------- | -----------
x-api-key | your-api-key
Authorization | your-api-token

### Response body

[IdentityVerification](#propiedades-de-una-verificacion-de-identidad)

# Plantillas de documento

Permite listar, obtener y rellenar plantillas de documentos PDF.

<aside class="notice">Estas plantillas son creadas únicamente desde el Web App. Si quieres usar esta funcionalidad ponte en contacto con el equipo de soporte de Keynua.</aside>

## Propiedades de una plantilla de documento

```json
{
  "templateId": "2021-05-07T22:10:14.935Z8f8bc671-626d-4212-9c8c-c5d5f9464fa6",
  "accountId": "48101c38-f770-4ea8-88ab-248e672d88bd",
  "name": "A document template",
  "creatorEmail": "creator@keynua.com",
  "fields": DocumentTemplateField[],
  "files": DocumentTemplateFile[],
  "updatedAt": "2021-05-07T22:10:14.935Z",
  "createdAt": "2021-05-07T22:10:14.935Z"
}
```

Atributo | Tipo | Opcional | Descripción
--------- | ----------- | ----------- | -----------
templateId | string | No | El id de la plantilla de documento
accountId | string | No | El id del usuario que creó la plantilla de documento
name | string | No | El nombre de la plantilla de documento
creatorEmail | string | No | El email del usuario que creó la plantilla de documento
fields | [DocumentTemplateField](#propiedades-de-documenttemplatefield)[] | No | Contiene las reglas para cada campo de la plantilla de documento. Los valores de estos campos serán utilizados para generar los archivos finales.
files | [DocumentTemplateFile](#propiedades-de-documenttemplatefile)[] | No | Los archivos pdf que serán utilizados como base para generar los archivos que incluyan los valores de los campos
updatedAt | string | No | La fecha y hora de la última modificación en formato ISO
createdAt | string | No | La fecha y hora de creación en formato ISO

### Propiedades de DocumentTemplateField

```json
{
  "id": "email-0",
  "name": "Email",
  "type": "string",
  "required": true,
  "default": "default value",
  "minLength": 2,
  "maxLength": 10,
  "regex": "^\\d?$",
  "placeholder": "A placeholder"
}
```

Atributo | Tipo  | Opcional | Descripción
--------- | ----------- | ----------- | -----------
id | string | No | El id del campo
name | string | No | El nombre del campo
type | string | No | El tipo del campo. `string`, `date` o `number`.
required | boolean | No | Si el campo es obligatorio
default | string | Sí | Un valor por defecto para el campo
minLength | number | Sí | La longitud mínima para campos de tipo `string`
maxLength | number | Sí | La longitud máxima para campos de tipo `string`
regex | string | Sí | Regex para validar campos de tipo `string`
placeholder | string | Sí | Texto adicional


### Propiedades de DocumentTemplateFile

```json
{
  "url": "https://s3.amazonaws.com/48101c38-f770-4ea8-88ab-25",
  "id": "b5d1b359-3736-424b-b83d-f0d0da910a89",
  "name": "isotype_stamp.pdf",
  "size": 3708
}
```

Atributo | Tipo  | Opcional | Descripción
--------- | ----------- | ----------- | -----------
url | string | No | Url que contiene el documento original
id | string | No | Id del archivo
name | boolean | No | Nombre del archivo
size | number | No | Tamaño del archivo

## Listar plantillas de documento

```ruby
require "uri"
require "net/http"

url = URI("https://api.stg.keynua.com/contract-manager-document-templates/api")

https = Net::HTTP.new(url.host, url.port)
https.use_ssl = true

request = Net::HTTP::Get.new(url)
request["x-api-key"] = 'YOUR-API-KEY-HERE'
request["authorization"] = 'YOUR-API-TOKEN-HERE'

response = https.request(request)
puts response.read_body
```

```python
import http.client

conn = http.client.HTTPSConnection("api.stg.keynua.com")
headers = {
  'x-api-key': "YOUR-API-KEY-HERE",
  'authorization': "YOUR-API-TOKEN-HERE",
}
conn.request("GET", "/contract-manager-document-templates/api", payload, headers)
res = conn.getresponse()
data = res.read()
print(data.decode("utf-8"))
```

```shell
curl --location --request GET 'https://api.stg.keynua.com/contract-manager-document-templates/api' \
  --header 'x-api-key: YOUR-API-KEY-HERE' \
  --header 'authorization: YOUR-API-TOKEN-HERE'
```

```javascript
const https = require("https");

var options = {
  'method': 'GET',
  'hostname': 'api.stg.keynua.com',
  'path': '/contract-manager-document-templates/api',
  'headers': {
    'x-api-key': 'YOUR-API-KEY-HERE',
    'authorization': 'YOUR-API-TOKEN-HERE'
  },
};

var req = https.request(options, function (res) {
  var chunks = [];

  res.on("data", function (chunk) {
    chunks.push(chunk);
  });

  res.on("end", function (chunk) {
    var body = Buffer.concat(chunks);
    console.log(body.toString());
  });

  res.on("error", function (error) {
    console.error(error);
  });
});

req.end();
```

> Success response

```json
{
  "templates": [
    {
      "templateId": "2021-05-07T22:10:14.935Z8f8bc671-626d-4212-9c8c-c5d5f9464fa6",
      "accountId": "48101c38-f570-4ea8-88ab-258e672d88bd",
      "name": "test 1",
      "creatorEmail": "creator@keynua.com",
      "fileCount": 5,
      "fieldCount": 2,
      "updatedAt": "2021-05-07T22:10:14.935Z",
      "createdAt": "2021-05-07T22:10:14.935Z"
    },
    {
      "templateId": "2021-02-11T21:18:18.463Z962ce87f-d3b7-4cbb-afa0-04e85e2791b2",
      "accountId": "48101c38-f770-4e28-88ab-258e672d88bd",
      "name": "test 2",
      "creatorEmail": "creator@keynua.com",
      "fileCount": 1,
      "fieldCount": 1,
      "updatedAt": "2021-02-11T21:18:18.463Z",
      "createdAt": "2021-02-11T21:18:18.463Z"
    }
  ],
  "next": "eyJwayI6IjQ4MTAxYzM4LWY3NzAtNGVhOC04OGFiLTI1OGU2NzJkODhiZDp0ZW1wbGF0ZSIsInJrIjoiMjAyMS0wMi0wMlQyMToxMzozNy42NDhaNGE3YWZiZDEtMTQ0Yi00YmRmLWI1NTUtOWFlZTQ2MDMxZGE1In0="
}
```

Permite obtener una lista de las plantillas de documento que pertenecen al usuario o a su organización.

### HTTP Request

`GET /contract-manager-document-templates/api`

### Headers

Key | Value
--------- | -----------
x-api-key | your-api-key
authorization | your-api-token

### Search params

Nombre | Tipo | Opcional | Descripción
--------- | ----------- | ----------- | -----------
limit | number | Sí | La cantidad máxima de items que el api debe devolver. Si no se envía, el api devuelve todos.
start | string | Sí | Sirve para obtener la siguiente porción de items en la lista. Recibe el valor de `next` que se obtiene en la respuesta.
organizational | boolean | Sí | `true` si se quiere las plantillas de documento de la organización


### Response body

Atributo | Tipo | Descripción
--------- | ----------- | -----------
templates | [TemplateItem](#response-body-templateitem) | Lista de plantillas de documento
next | string | `opcional` Envía este valor en `start` para obtener la siguiente porción de la lista. Si no se encuentra en la respuesta, entonces no quedan más items en la lista.


### Response body TemplateItem

Atributo | Tipo | Descripción
--------- | ----------- | -----------
templateId | string | El id de la plantilla de documento
accountId | string | El id del usuario que creó la plantilla de documento
name | string | El nombre de la plantilla de documento
creatorEmail | string | El email del usuario que creó la plantilla de documento
fileCount | number | Cantidad de archivos en la plantilla
fieldCount | number | Cantidad de campos en la plantilla
updatedAt | string | La fecha y hora de la última modificación en formato ISO
createdAt | string | La fecha y hora de creación en formato ISO

## Obtener plantilla de documento

```ruby
require "uri"
require "net/http"

url = URI("https://api.stg.keynua.com/contract-manager-document-templates/api/{templateId}")

https = Net::HTTP.new(url.host, url.port)
https.use_ssl = true

request = Net::HTTP::Get.new(url)
request["x-api-key"] = 'YOUR-API-KEY-HERE'
request["authorization"] = 'YOUR-API-TOKEN-HERE'

response = https.request(request)
puts response.read_body
```

```python
import http.client

conn = http.client.HTTPSConnection("api.stg.keynua.com")
headers = {
  'x-api-key': "YOUR-API-KEY-HERE",
  'authorization': "YOUR-API-TOKEN-HERE",
}
conn.request("GET", "/contract-manager-document-templates/api/{templateId}", payload, headers)
res = conn.getresponse()
data = res.read()
print(data.decode("utf-8"))
```

```shell
curl --location --request GET 'https://api.stg.keynua.com/contract-manager-document-templates/api/{templateId}' \
  --header 'x-api-key: YOUR-API-KEY-HERE' \
  --header 'authorization: YOUR-API-TOKEN-HERE'
```

```javascript
const https = require("https");

var options = {
  'method': 'GET',
  'hostname': 'api.keynua.com',
  'path': '/contract-manager-document-templates/api/{templateId}',
  'headers': {
    'x-api-key': 'YOUR-API-KEY-HERE',
    'authorization': 'YOUR-API-TOKEN-HERE'
  },
};

var req = https.request(options, function (res) {
  var chunks = [];

  res.on("data", function (chunk) {
    chunks.push(chunk);
  });

  res.on("end", function (chunk) {
    var body = Buffer.concat(chunks);
    console.log(body.toString());
  });

  res.on("error", function (error) {
    console.error(error);
  });
});

req.end();
```

> Si la plantilla fue obtenida satisfactoriamente, el API retorna un Json estructurado como aparece en la sección de [Plantilla de documento](#propiedades-de-una-plantilla-de-documento)

Permite obtener una plantilla de documento.

### HTTP Request

`GET /contract-manager-document-templates/api/{templateId}`

### Headers

Key | Value
--------- | -----------
x-api-key | your-api-key
authorization | your-api-token

## Generar documentos rellenados

```ruby
require 'uri'
require 'net/http'
require 'openssl'

url = URI("https://api.stg.keynua.com/contract-manager-document-templates/api/create-filled-files/{templateId}")

http = Net::HTTP.new(url.host, url.port)
http.use_ssl = true
http.verify_mode = OpenSSL::SSL::VERIFY_NONE

request = Net::HTTP::Post.new(url)
request["authorization"] =
request["x-api-key"] = 'YOUR-API-KEY-HERE'
request["authorization"] = 'YOUR-API-TOKEN-HERE'
request["Content-Type"] = "application/json"
request.body = "{\n  \"fieldValues\": [\n    {\n      \"name\": \"email-0\",\n      \"value\": \"user@mail.com\"\n    },\n    {\n      \"name\": \"date-0\",\n      \"value\": \"2020-10-09\"\n    }\n  ]\n}"

response = http.request(request)
puts response.read_body
```

```python
import http.client
import json

conn = http.client.HTTPSConnection("api.stg.keynua.com")

payload = json.dumps({
  "fieldValues": [
    {
      "name": "email-0",
      "value": "user@mail.com"
    },
    {
      "name": "date-0",
      "value": "2020-10-09"
    }
  ]
})

headers = {
  'x-api-key': "YOUR-API-KEY-HERE",
  'authorization': "YOUR-API-TOKEN-HERE",
  'Content-Type': 'application/json'
}

conn.request("POST", "/contract-manager-document-templates/api/create-filled-files/{templateId}", payload, headers)

res = conn.getresponse()
data = res.read()

print(data.decode("utf-8"))
```

```shell
curl --location --request POST 'https://api.stg.keynua.com/contract-manager-document-templates/api/create-filled-files/{templateId} \
  --header 'x-api-key: YOUR-API-KEY-HERE' \
  --header 'authorization: YOUR-API-TOKEN-HERE'
  --header 'Content-Type: application/json' \
  --data-raw '{
    "fieldValues": [
      {
        "name": "email-0",
        "value": "user@mail.com"
      },
      {
        "name": "date-0",
        "value": "2020-10-09"
      }
    ]
  }'
```

```javascript
const https = require("https");

var options = {
  method: 'POST',
  hostname: 'api.stg.keynua.com',
  path: '/contract-manager-document-templates/api/create-filled-files/{templateId',
  headers: {
    "x-api-key": "YOUR-API-KEY-HERE",
    "authorization": "YOUR-API-TOKEN-HERE"
    "Content-Type": "application/json"
  },
};

var req = https.request(options, function (res) {
  var chunks = [];

  res.on("data", function (chunk) {
    chunks.push(chunk);
  });

  res.on("end", function (chunk) {
    var body = Buffer.concat(chunks);
    console.log(body.toString());
  });

  res.on("error", function (error) {
    console.error(error);
  });
});

var postData = JSON.stringify({
  "fieldValues": [
    {
      "name": "email-0",
      "value": "user@mail.com"
    },
    {
      "name": "date-0",
      "value": "2020-10-09"
    }
  ]
});

req.write(postData);

req.end();
```

> Success response:

```json
{
  "files": [
    {
      "id": "b5d1b359-3736-424b-b83d-f0d0da910a89",
      "storageId": "eyJidWNrZXQiOiJjb250cmFjdC1tYW5hZ2VyLWRvY3Vt",
      "url": "https://s3.amazonaws.com/id-del-documento",
      "size": 8568,
      "sha256": "edd34e53e6b709fc4344f6799a8c228320e879fd7f92c95ed6ad8d7c4e0cd812"
    },
    {
      "id": "428c25aa-6d9e-405e-9c19-9fafc9f1a3ec",
      "storageId": "eyJidWNrZXQiOiJjb250cmFjdC1tYW5hZ2VyLWRvY3Vt",
      "url": "https://s3.amazonaws.com/id-del-documento",
      "size": 56628,
      "sha256": "b4b488d71896341ff6520881e56da7e5cfe41a603de5f16eef68114c2c9acda3"
    }
  ]
}
```

En base a cada documento de una plantilla, este API genera otros documentos pdf que incluyen el valor de cada campo enviado.

### HTTP Request

`POST /contract-manager-document-templates/api/create-filled-files/{templateId}`

### Headers

Key | Value
--------- | -----------
x-api-key | your-api-key
authorization | your-api-token
Content-Type | application/json

### Body

Atributo | Tipo | Opcional | Descripción
--------- | ----------- | ----------- | -----------
fieldValues | [FieldValues](#propiedades-de-fieldvalues)[] | No | Lista de items que contienen el id y valor de cada campo

### Propiedades de FieldValues

Atributo | Tipo | Descripción
--------- | ----------- | -----------
name | string | Id que indica a qué [DocumentTemplateField](#propiedades-de-documenttemplatefield) de la plantilla corresponde `value`
value | string | Valor del campo que es validado con las reglas de [DocumentTemplateField](#propiedades-de-documenttemplatefield)

### Response body item

Atributo | Tipo | Descripción
--------- | ----------- | -----------
id | string | Id del archivo dentro de la plantilla
storageId | string | Id de almacenamiento. Se puede utilizar para [crear contratos](#crear-un-contrato).
url | string | Url para descargar el documento generado
size | number | Tamaño en bytes del documento generado
sha256 | string | Hash sha256 del documento generado

# Webhooks

Los Webhooks permiten suscribirte a ciertos eventos de un Contrato o de una Verificación de identidad. Por ejemplo cuando un contrato es creado, cuando ocurre un error en el proceso de firma o el contrato ha sido firmado satisfactoriamente. Cuando ocurre uno de estos eventos, enviaremos un request **HTTP POST** a la API configurada en el webhook.

## Configuración del Webhook

<aside class="warning">Para poder configurar tu Webhook debes contactar al equipo de Keynua</aside>

Una vez ya tengas una cuenta en el ambiente de pruebas de Keynua, puedes acceder a la sección [Developers](https://app.stg.keynua.com/developers) y configurar tu Webhook.

Si tu API necesita unos headers específicos, puedes agregarlo en la configuración del Webhook y nosotros lo enviaremos en cada request. También puedes desactivar las notificaciones de eventos para las verificaciones de identidad luego de crear el webhook.

Los eventos son disparados por las mismas circunstancias para contratos y para verificación de identidad. Entre los eventos que puedes escoger están:

Evento | Descripción
--------- | -----------
Created | Serás notificado cuando un contrato o verificación de identidad fue creado satisfactoriamente
Started | Serás notificado cuando un contrato o verificación de identidad fue creado satisfactoriamente y está listo para ser firmado o completado. **Recomendamos usar este evento en lugar del evento Created ya que este evento te notificará cuando el contrato está listo para comenzar el proceso de firma**
Finished | Serás notificado cuando el contrato o verificación de identidad ha sido completado por todos y finalizó correctamente
Deleted | Serás notificado cuando el contrato ha sido eliminado
InputProvided | Serás notificado cuando se asigne el valor del atributo `inputProvidedAt` del contrato. **Este evento solo se notifica la primera vez que el contrato se inicia**
ItemWorking | Serás notificado cada vez que se comienza a procesar un [Item](#propiedades-de-un-item)
ItemSuccess | Serás notificado cada vez que un [Item](#propiedades-de-un-item) ha concluído satisactoriamente
ItemError | Serás notificado cada vez que ocurre un error en un [Item](#propiedades-de-un-item)
UserFinished | Serás notificado cuando un usuario específico haya completado todos sus elementos de firma en el contrato o verificación de identidad, sin esperar a que los demás usuarios también terminen
OTPCreated | Serás notificado cada vez que se envíe un [OTP](#otp) de tipo `webhook` al usuario

Una vez configurado el Webhook, te llegará un email de confirmación al correo que ingresaste. Luego, debes seleccionar la opción **Habilitar** para poder activar el Webhook. Keynua enviará un HTTP POST al API configurado y será activado si cumple estos requisitos:

* El API debe ser de acceso público
* El API debe ser HTTPS
* El API debe retornar status code 200 y el body del response debe ser `KEYNUA`

Una vez tengas habilitado tu Webhook, puedes comenzar a escuchar las notificaciones de tus contratos siguiendo la siguiente [Especificación del Webhook](#especificación-del-webhook).

<aside class="notice">Si ya estás listo para integrar en producción, por favor contacta al equipo de <code>Keynua</code></aside>

## Especificación del Webhook

El request tendrá la siguiente estructura

### Headers

```json
{
	"headers": {
		"Content-Type": "application/json",
		"X-Keynua-Webhook-Type": "ContractFinished",
		"X-Keynua-Webhook-TS": "1604957455847",
		"X-Keynua-Webhook-Token": "12fafbc...",
		"X-Keynua-Webhook-Sig": "ec7584cb...",
		"X-Keynua-Webhook-SigV2": "f2a13aa..."
	}
}
```

Key                 | Value
------------------ | -----------
Content-Type | application/json
x-keynua-webhook-sig | Firma del request para el control de la manipulación de la petición. Para más información revisa la sección de [Verificar Keynua Signature Webhook](#verificar-keynua-signature-webhook)
x-keynua-webhook-sigV2 | Firma del request V2 para el control de la manipulación de la petición. Para más información revisa la sección de [Verificar Keynua Signature Webhook V2](#verificar-keynua-signature-webhook-v2)
x-keynua-webhook-ts | Numero de milisegundos desde UNIX Epoch (01/01/1970) cuando se envió el evento
x-keynua-webhook-type | Nombre del evento emitido
x-keynua-webhook-token | Token unico generado por request con una integridad de 24 horas

### Body

```json
{
	"type": "ContractFinished",
	"accountId": "d6c5ce27-fa63-4fb8-8f0f-83278c6b7985",
	"payload": { ... }
}
```

Atributo | Tipo | Descripción
--------- | ----------- | -----------
type | string | Nombre del [tipo de evento](#tipos-de-eventos-webhook) emitido. Puede ser `ContractCreated`, `ContractStarted`, `ContractItemUpdated`, `ContractUserUpdated`, `ContractFinished`, `ContractDeleted`, `IdentityVerificationCreated`, `IdentityVerificationStarted`, `IdentityVerificationUserUpdated`, `IdentityVerificationFinished`, `IdentityVerificationItemUpdated`, o `OTPCreated`
accountId | string | Codigo de la cuenta propietaria del webhook
payload | object | Datos del evento que varian segun el valor de [type](#tipos-de-eventos-webhook)

Si el contrato o la verificación tiene [etiquetas](#etiquetas), `payload.labels` trae el snapshot `{ id, name, color }`. Solo aparece cuando hay al menos una. Llega en `ContractCreated`, `ContractStarted`, `ContractFinished`, `ContractDeleted`, `ContractInputProvided`, `ContractItemUpdated`, `ContractUserUpdated` y en los equivalentes `IdentityVerificationCreated`, `IdentityVerificationStarted`, `IdentityVerificationFinished`, `IdentityVerificationDeleted`, `IdentityVerificationInputProvided`, `IdentityVerificationItemUpdated` e `IdentityVerificationUserUpdated`. `OTPCreated` no lo incluye.

## Tipos de Eventos Webhook
Keynua enviará un request a tu API configurado por cada Evento registrado. En esta tabla podrás ver la relación que existe entre cada evento registrado y los tipos de eventos disponibles

Evento del Webhook | Tipo de Evento
--------| ----------
Created | [ContractCreated](#propiedades-de-contractcreated) o [IdentityVerificationCreated](#propiedades-de-identityverificationcreated)
Started | [ContractStarted](#propiedades-de-contractstarted) o [IdentityVerificationStarted](#propiedades-de-identityverificationstarted)
Finished | [ContractFinished](#propiedades-de-contractfinished) o [IdentityVerificationFinished](#propiedades-de-identityverificationfinished)
Deleted | [ContractDeleted](#propiedades-de-contractdeleted)
InputProvided | [ContractInputProvided](#propiedades-de-contractinputprovided)
ItemWorking | [ContractItemUpdated](#propiedades-de-contractitemupdated) o [IdentityVerificationItemUpdated](#propiedades-de-identityverificationitemupdated). Item.state `working`
ItemSuccess | [ContractItemUpdated](#propiedades-de-contractitemupdated) o [IdentityVerificationItemUpdated](#propiedades-de-identityverificationitemupdated). Item.state `success`
ItemError | [ContractItemUpdated](#propiedades-de-contractitemupdated) o [IdentityVerificationItemUpdated](#propiedades-de-identityverificationitemupdated). Item.state `error`
UserFinished | [ContractUserUpdated](#propiedades-de-contractuserupdated) o [IdentityVerificationUserUpdated](#propiedades-de-identityverificationuserupdated). user.status `done`
OTPCreated | [OTPCreated](#propiedades-de-otpcreated)

### Propiedades de ContractCreated

> Ejemplo de Body

```json
{
	"type": "ContractCreated",
	"accountId": "00000000-0000-0000-0000-000000000000",
	"payload": {
		"contractId": "00000000-0000-0000-0000-000000000001",
		"reference": "",
		"title": "Mi primer webhook",
		"description": "Ejemplo de mi primer webhook",
		"language": "es",
		"createdAt": "2020-01-01T00:00:00.000Z",
		"docCount": 0,
		"itemCount": 0,
		"userCount": 1,
		"metadata": {}
	}
}
```

Se emite cuando el contrato ha sido creado.

Atributo | Tipo | Descripción
--------- | ----------- | -----------
contractId | string | Codigo del contrato
reference | string | Referencia del contrato
title | string | Titulo del contrato
templateId | string | Identificador del Template
description | string | Descripcion del contrato
language | string | Idima del contrato
createdAt | string | Fecha de creacion del contrato
docCount | integer | Cantidad de documentos que tiene el contrato
itemCount | integer | Cantidad de items que tiene el contrato
userCount | integer | Cantidad de usuarios que tiene el contrato
metadata | integer | Metada del contrato. Esta Metadata será la misma que se envió al [crear un Contrato](#crear-un-contrato)

### Propiedades de ContractStarted

> Ejemplo de Body

```json
{
	"type": "ContractStarted",
	"accountId": "00000000-0000-0000-0000-000000000000",
	"payload": {
		"contractId": "00000000-0000-0000-0000-000000000001",
		"reference": null,
		"title": "Mi primer webhook",
		"language": "es",
		"createdAt": "2020-01-01T00:00:00.000Z",
		"startedAt": "2020-01-01T01:00:00.000Z",
		"docCount": 1,
		"itemCount": 14,
		"userCount": 1,
		"longCode": "1a2b3c4d5e6f7a8b9c0d1e2f3a4b5c6d7e8f9a0b1c2d3e4f5a6b7c8d9e0f1a2b",
		"shortCode": "123456",
		"metadata": {},
		"users": [
			{
				"id": 0,
				"name": "John Doe",
				"email": "example@keynua.com",
				"phone": null,
				"ref": null,
				"groups": [
					"signers"
				]
			}
		],
		"documents": [
			{
				"name": "sample.pdf",
				"type": "application/pdf",
				"size": 3028,
				"url": "https..."
			}
		]
	}
}
```

Se emite cuando el contrato está listo para ser firmado.

Atributo | Tipo | Descripción
--------- | ----------- | -----------
contractId | string | Código del contrato
reference | string | Referencia del contrato
title | string | Titulo del contrato
templateId | string | Identificador del Template
description | string | Descripción del contrato
language | string | Idioma del contrato
createdAt | string | Fecha de creación del contrato
startedAt | string | Fecha de inicio del proceso de firma del contrato
docCount | integer | Cantidad de documentos que tiene el contrato
itemCount | integer | Cantidad de items que tiene el contrato
userCount | integer | Cantidad de usuarios que tiene el contrato
metadata | integer | Metadata del contrato. Esta Metadata será la misma que se envió al [crear un Contrato](#crear-un-contrato)
longCode | string | Código largo del contrato
shortCode | string | Código corto del contrato para facilitar su identificación
users | array | Arreglo de [Usuarios](#propiedades-de-un-usuario-webhook) del Contrato
documents | array | Arreglo de [Documentos](#propiedades-de-un-documento-webhook) del contrato

### Propiedades de ContractFinished

> Ejemplo de Body

```json
{
	"type": "ContractFinished",
	"accountId": "00000000-0000-0000-0000-000000000000",
	"payload": {
		"contractId": "00000000-0000-0000-0000-000000000001",
		"reference": null,
		"title": "Testing WH CC",
		"language": "es",
		"createdAt": "2020-01-01T00:00:00.000Z",
		"startedAt": "2020-01-01T01:00:00.000Z",
		"finishedAt": "2020-01-01T02:00:00.000Z",
		"docCount": 1,
		"itemCount": 14,
		"userCount": 1,
		"longCode": "1a2b3c4d5e6f7a8b9c0d1e2f3a4b5c6d7e8f9a0b1c2d3e4f5a6b7c8d9e0f1a2b",
		"shortCode": "123456",
		"metadata": {},
		"users": [
			{
				"id": 0,
				"name": "John Doe",
				"email": "example@keynua.com",
				"phone": null,
				"ref": null,
				"groups": [
					"signers"
				],
				"idInfo": {
					"type": "pe-id",
					"idNumber": "12345678",
					"verificationDigit": "9",
					"names": "Juan",
					"lastName": "Perez Alvarez",
					"birthDate": "1992-11-20",
					"expirationDate": "2026-03-17"
					"address": "Some address",
				}
			}
		],
		"documents": [
			{
				"name": "sample.pdf",
				"type": "application/pdf",
				"size": 3028,
				"url": "https..."
			}
		],
    "pdfItems": [
      {
        "title": "Certificado y documentos",
        "url": "https://cmfiles.keynua.com/contracts/48ae1990...",
        "individuals": [
          {
            "title": "pdf.24.1.test_contract_1.pdf",
            "url": "https://cmfiles.keynua.com/contracts/48ae1990...",
            "userIds": [0]
          },
          {
            "title": "pdf.24.1.test_contract_2.pdf",
            "url": "https://cmfiles.keynua.com/contracts/48ae1990...",
            "userIds": [1]
          }
        ]
      }
    ],
	"alerts": [
		{
			"type": "reniec",
			"data": {
				"code": "dniExpired",
				"userId": 0,
				"dni": "12345678"
			}
		}
	]
	}
}
```

Se emite cuando el contrato ha sido firmado por todos y ha finalizado correctamente.

Atributo | Tipo | Descripción
--------- | ----------- | -----------
contractId | string | Código del contrato
reference | string | Referencia del contrato
title | string | Titulo del contrato
templateId | string | Identificador del Template
description | string | Descripción del contrato
language | string | Idioma del contrato
createdAt | string | Fecha de creación del contrato
startedAt | string | Fecha de inicio del proceso de firma del contrato
finishedAt | string | Fecha de finalización del proceso de firma del contrato
docCount | integer | Cantidad de documentos que tiene el contrato
itemCount | integer | Cantidad de items que tiene el contrato
userCount | integer | Cantidad de usuarios que tiene el contrato
metadata | integer | Metadata del contrato. Esta Metadata será la misma que se envió al [crear un Contrato](#crear-un-contrato)
longCode | string | Código largo del contrato
shortCode | string | Código corto del contrato para facilitar su identificación
users | array | Arreglo de [Usuarios](#propiedades-de-un-usuario-webhook) del Contrato
documents | array | Arreglo de [Documentos](#propiedades-de-un-documento-webhook) del contrato. Acá encontrarás los **documentos originales del contrato**, NO el documento final de firma. Si lo que quieres es el documento final de firma, podrás obtenerlo desde el [Item](#propiedades-de-un-item) **PDF** en [ContractItemUpdated](#propiedades-de-contractitemupdated)
pdfItems | array | Arreglo de [PDF Items](#propiedades-de-un-pdf-item). Este incluirá información sobre los documentos finales del contrato y te permitirá descargarlos. **Para identificaciones este atributo no existe.**
alerts | array | Arreglo de [Alertas](#propiedades-de-una-alerta) del contrato

### Propiedades de un PDF item

Contiene datos que permiten obtener los documentos finales del contrato.

Atributo | Tipo | Descripción
--------- | ----------- | -----------
title | string | Título del item
url | string | URL que permite descargar el documento. **Expira en 12 horas**
individuals | array | Arreglo de [documentos individuales](#propiedades-de-un-documento-individual) cada uno con las firmas de las personas correspondientes. Solo es incluído en contratos configurados para producir documentos individuales.

### Propiedades de un documento individual

Atributo | Tipo | Descripción
--------- | ----------- | -----------
title | string | Nombre del documento
url | string | URL que permite descargar el documento. **Expira en 12 horas**
userIds | array | Arreglo de números. Son los ids de los usuarios que firmaron el documento individual. Si el contrato no ha sido configurado para tener firmantes por documento, entonces este atributo no será incluido y se puede asumir que todos los firmantes han firmado este documento.

### Propiedades de ContractDeleted

> Ejemplo de Body

```json
{
  "type": "ContractDeleted",
  "accountId": "3c6ed45d-93e7-49b1-a6e4-99e274dffe15",
  "payload": {
    "language": "es",
    "reference": "ref",
    "contractId": "0a957760-910e-11ec-a9d7-d9cff2a71c0ee1",
    "accountId": "3c6ed45d-93e7-49b1-a6e4-99e274dffe15",
    "createdAt": "2022-02-18T22:56:43.478Z",
    "startedAt": "2022-02-18T22:56:46.506Z",
    "accountEmail": "john.doe@gmail.com",
    "organizationId": "48101c38-f770-41a8-88ab-258e672d88bd",
    "accountName": "John Doe",
    "title": "Rent contract",
    "templateId": "rent-template",
    "docCount": 1,
    "itemCount": 23,
    "userCount": 1,
    "metadata": {
      "customAttr": "customData"
    },
    "deletedAt": "2022-02-24T00:00:18.622Z"
  }
}
```

Se emite cuando el contrato ha sido eliminado.

Atributo | Tipo | Descripción
--------- | ----------- | -----------
language | string | Idima del contrato
reference | string | Referencia del contrato
contractId | string | Código del contrato
accountId | string | Código de la cuenta propietaria del webhook
createdAt | string | Fecha de creacion del contrato
startedAt | string | Fecha de inicio del proceso de firma del contrato
accountEmail | string | Email de la cuenta creadora del contrato
organizationId | string o undefined | Código de la organización de la cuenta creadora del contrato
accountName | string | Nombre de la persona creadora del contrato
title | string | Titulo del contrato
templateId | string | Identificador del Template
docCount | integer | Cantidad de documentos que tiene el contrato
itemCount | integer | Cantidad de items que tiene el contrato
userCount | integer | Cantidad de usuarios que tiene el contrato
metadata | integer | Metada del contrato. Esta Metadata será la misma que se envió al [crear un Contrato](#crear-un-contrato)
deletedAt | string | Fecha de eliminación del contrato

### Propiedades de ContractItemUpdated

> Ejemplo de Body

```json
{
	"type": "ContractItemUpdated",
	"accountId": "00000000-0000-0000-0000-000000000000",
	"payload": {
		"contractId": "00000000-0000-0000-0000-000000000001",
		"reference": null,
		"title": "Testing WH CC",
		"language": "es",
		"createdAt": "2020-01-01T00:00:00.000Z",
		"startedAt": "2020-01-01T01:00:00.000Z",
		"docCount": 1,
		"itemCount": 14,
		"userCount": 1,
		"longCode": "1a2b3c4d5e6f7a8b9c0d1e2f3a4b5c6d7e8f9a0b1c2d3e4f5a6b7c8d9e0f1a2b",
		"shortCode": "123456",
		"metadata": {},
		"item": {
			"id": 0,
			"refId": "signersemail",
			"state": "working",
			"version": 1,
			"stageIndex": 0,
			"type": "email",
			"title": "Mail de inicio de firma",
			"value": null
		},
		"user": {
			"id": 0,
			"name": "John Doe",
			"email": "example@keynua.com",
			"phone": null,
			"ref": null,
			"groups": [
				"signers"
			]
		}
	}
}
```

Se emite cuando un elemento del contrato ha cambiado de estado. Los estados pueden ser `working`, `success`, `error`

La [integridad documental](#integridad-del-documento-de-identidad) utiliza este mismo evento para comunicar cambios del item `livenessinput`; no existe un evento exclusivo de integridad. Consulta el [seguimiento de validaciones documentales](#seguimiento-de-validaciones-documentales) para interpretar sus estados y errores.

Atributo | Tipo | Descripción
--------- | ----------- | -----------
contractId | string | Código del contrato
reference | string | Referencia del contrato
title | string | Titulo del contrato
templateId | string | Identificador del Template
description | string | Descripción del contrato
language | string | Idioma del contrato
createdAt | string | Fecha de creación del contrato
startedAt | string | Fecha de inicio del proceso de firma del contrato
docCount | integer | Cantidad de documentos que tiene el contrato
itemCount | integer | Cantidad de items que tiene el contrato
userCount | integer | Cantidad de usuarios que tiene el contrato
metadata | integer | Metadata del contrato. Esta Metadata será la misma que se envió al [crear un Contrato](#crear-un-contrato)
longCode | string | Código largo del contrato
shortCode | string | Código corto del contrato para facilitar su identificación
item | object | [Item](#propiedades-de-un-item) del contrato que ha cambiado de estado
user | object | [Usuario](#propiedades-de-un-usuario-webhook) al que pertenece el elemento modificado. Si el valor es null el elemento le pertenece a todos los usuarios

#### Seguimiento de validaciones documentales

Estas indicaciones aplican a los eventos [ContractItemUpdated](#propiedades-de-contractitemupdated) e [IdentityVerificationItemUpdated](#propiedades-de-identityverificationitemupdated) de un item `livenessinput`. Los siguientes ejemplos son fragmentos de `payload.item`, no cuerpos completos de webhook. Cada actualización se envía como un evento individual con la estructura documentada para su tipo.

Estado del item | Interpretación
--------- | -----------
`working` | Las validaciones siguen procesándose. No es una aprobación ni un rechazo.
`error` | El intento requiere una corrección. Consulta `value.code`, muestra `value.message` y sigue las instrucciones del flujo; `value.retry`, cuando está disponible, indica qué capturas repetir.
`success` | Las validaciones configuradas en ese item finalizaron correctamente. No equivale a que toda la transacción haya finalizado y, si no se activó integridad en una captura compatible, tampoco prueba que se haya evaluado integridad.

> Ejemplo parcial durante el procesamiento:

```json
{
  "id": 10,
  "type": "livenessinput",
  "version": 1,
  "state": "working"
}
```

> Ejemplo parcial de un intento no aprobado por integridad:

```json
{
  "id": 10,
  "type": "livenessinput",
  "version": 1,
  "state": "error",
  "value": {
    "code": "NotPassed",
    "message": "El documento no superó la validación de integridad. Vuelve a tomar las fotos del documento.",
    "itemsThatNeedToChange": [10],
    "retry": "document"
  }
}
```

> Ejemplo parcial de un intento posterior aprobado:

```json
{
  "id": 10,
  "type": "livenessinput",
  "version": 2,
  "state": "success"
}
```

Los identificadores y versiones son ilustrativos. Relaciona las actualizaciones por la transacción, el item y su versión; no interpretes un resultado de un intento anterior como el resultado del nuevo. El `value` es el valor público del item, no el detalle interno de integridad. Consulta [errores de livenessinput](#livenessinput) para los límites del diagnóstico y los reintentos.

### Propiedades de ContractUserUpdated

> Ejemplo de Body

```json
{
	"type": "ContractUserUpdated",
	"accountId": "00000000-0000-0000-0000-000000000000",
	"payload": {
		"contractId": "00000000-0000-0000-0000-000000000001",
		"reference": null,
		"title": "Mi contrato",
		"templateId": "template-id",
		"language": "es",
		"createdAt": "2020-01-01T00:00:00.000Z",
		"startedAt": "2020-01-01T01:00:00.000Z",
		"docCount": 1,
		"itemCount": 14,
		"userCount": 2,
		"longCode": "1a2b3c4d5e6f7a8b9c0d1e2f3a4b5c6d7e8f9a0b1c2d3e4f5a6b7c8d9e0f1a2b",
		"shortCode": "123456",
		"metadata": {},
		"user": {
			"id": 0,
			"name": "John Doe",
			"ref": "user-ref",
			"email": "example@keynua.com",
			"phone": "+51999888777",
			"groups": [
				"signers"
			],
			"metadata": null,
			"documentNumber": "12345678",
			"status": "done"
		},
		"otherUsers": [
			{
				"id": 1,
				"name": "Jane Doe",
				"ref": "other-ref",
				"email": "jane@keynua.com",
				"phone": "+51999888666",
				"groups": [
					"signers"
				],
				"metadata": null,
				"status": "working"
			}
		]
	}
}
```

Se emite cuando un usuario específico ha completado todos sus elementos de firma en el contrato, sin esperar a que los demás usuarios también terminen.

Atributo | Tipo | Descripción
--------- | ----------- | -----------
contractId | string | Código del contrato
reference | string | Referencia del contrato
title | string | Titulo del contrato
templateId | string | Identificador del Template
language | string | Idioma del contrato
createdAt | string | Fecha de creación del contrato
startedAt | string | Fecha de inicio del proceso de firma del contrato
docCount | integer | Cantidad de documentos que tiene el contrato
itemCount | integer | Cantidad de items que tiene el contrato
userCount | integer | Cantidad de usuarios que tiene el contrato
metadata | object | Metadata del contrato. Esta Metadata será la misma que se envió al [crear un Contrato](#crear-un-contrato)
longCode | string | Código largo del contrato
shortCode | string | Código corto del contrato para facilitar su identificación
user | object | [Usuario](#propiedades-de-un-usuario-userupdated) que completó sus elementos de firma
otherUsers | array | Arreglo de [Usuarios](#propiedades-de-un-usuario-userupdated) restantes del contrato con su estado actual

### Propiedades de un Usuario UserUpdated

```json
{
	"id": 0,
	"name": "John Doe",
	"ref": "user-ref",
	"email": "example@keynua.com",
	"phone": "+51999888777",
	"groups": [
		"signers"
	],
	"metadata": null,
	"documentNumber": "12345678",
	"status": "done",
	"customFieldsInfo": {
		"id": "11111111-1111-1111-1111-111111111111",
		"name": "Datos laborales",
		"fields": {
			"department": { "value": "Legal", "label": "Departamento" },
			"level": { "value": 5, "label": "Nivel" },
			"region": { "value": "north", "label": "Región" }
		}
	}
}
```

Atributo | Tipo | Descripción
--------- | ----------- | -----------
id | integer | Identificador único del usuario en el contrato
name | string | El nombre del usuario
ref | string | Referencia del usuario
email | string | El correo electrónico del usuario
phone | string | El teléfono del usuario
groups | array | Nombre de los grupos a los que pertenece el usuario
metadata | object | Metadata del usuario
documentNumber | string | Número de documento del usuario
status | string | Estado del usuario. Puede ser `pending`, `working`, `error` o `done`
customFieldsInfo | object | `optional` [Campos personalizados](#campos-personalizados) del firmante. Snapshot (`id`, `name`, `fields`) enviado al crear el contrato. Si el usuario no tenía campos, el atributo no se incluye.

### Propiedades de ContractInputProvided

> Ejemplo de Body

```json
{
  "type": "ContractInputProvided",
  "accountId": "00000000-0000-0000-0000-000000000001",
  "payload":{
    "contractId": "00000000-0000-0000-0000-000000000001",
    "reference": null,
    "title": "Contrato de trabajo",
    "templateId": "draw-simple",
    "language": "es",
    "createdAt": "2024-05-06T17:53:58.549Z",
    "startedAt": "2024-05-06T17:53:59.093Z",
    "inputProvidedAt": "2024-05-06T17:55:36.246Z",
    "docCount": 1,
    "itemCount": 7,
    "userCount": 1,
    "longCode": "8dc1757e94522e4719a635b7a7532052b24431632a01622cf4ee5cb2552db28b",
    "shortCode": "817579",
  }
}
```

Se emite cuando se asigna el valor del atributo `inputProvidedAt` del contrato.

Atributo | Tipo | Descripción
--------- | ----------- | -----------
accountId | string | Identificador único de la cuenta con la que se creó el contrato
contractId | string | Identificador único del contrato
reference | string | Referencia del contrato
title | string | Titulo del contrato
templateId | string | Identificador del Template
language | string | Idioma del contrato
createdAt | string | Fecha de creación del contrato
startedAt | string | Fecha de inicio del proceso de firma del contrato
inputProvidedAt | string | Fecha de inicio del proceso de firma del contrato
docCount | integer | Cantidad de documentos que tiene el contrato
itemCount | integer | Cantidad de items que tiene el contrato
userCount | integer | Cantidad de usuarios que tiene el contrato
longCode | string | Código largo del contrato
shortCode | string | Código corto del contrato para facilitar su identificación
metadata | object | Metadata del contrato

### Propiedades de IdentityVerificationCreated

> Ejemplo de Body

```json
{
	"type": "IdentityVerificationCreated",
	"accountId": "00000000-0000-0000-0000-000000000000",
	"payload": {
        "language": "es",
        "reference": "12345678",
        "contractId": "00000000-0000-0000-0000-000000000000",
        "documentNumber": "12345678",
        "id": "00000000-0000-0000-0000-000000000000",
        "accountId": "00000000-0000-0000-0000-000000000000",
        "createdAt": "2020-01-01T00:00:00.000Z",
        "accountEmail": "account@mail.com",
        "organizationId": "00000000-0000-0000-0000-000000000000",
        "accountName": "Patrick Star",
        "title": "Identificación de 12345678"
	}
}
```

Se emite cuando una verificación de identidad ha sido creada.

Atributo | Tipo | Descripción
--------- | ----------- | -----------
language | string | Lenguaje con el cual se completará el proceso de identificación
reference | string | Campo libre. Útil para realizar búsquedas.
contractId | string | Id interno
documentNumber | string | Número de documento nacional de identificación
id | string | Identificador único de la verificación
accountId | string | Id de la cuenta que creó la verificación
createdAt | string | Fecha y hora de creación en formato ISO
accountEmail | string | Email de la cuenta que creó la verificación
organizationId | string | Id de la organización en la que se creó la verificación
accountName | string | Nombre de la cuenta que creó la verificación
title | string | Título de la verificación

### Propiedades de IdentityVerificationStarted

> Ejemplo de Body

```json
{
	"type": "IdentityVerificationStarted",
	"accountId": "00000000-0000-0000-0000-000000000000",
	"payload": {
        "language": "es",
        "reference": "12345678",
        "contractId": "00000000-0000-0000-0000-000000000000",
        "documentNumber": "12345678",
        "id": "00000000-0000-0000-0000-000000000000",
        "accountId": "00000000-0000-0000-0000-000000000000",
        "createdAt": "2020-01-01T00:00:00.000Z",
        "startedAt": "2020-01-01T00:00:00.000Z",
        "accountEmail": "account@mail.com",
        "organizationId": "00000000-0000-0000-0000-000000000000",
        "accountName": "Patrick Star",
        "title": "Identificación de 12345678",
        "userEmail": "user@mail.com",
        "userPhone": "23456789",
        "userToken": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9...ZlOWJiMC1hNmUzLTExZWItOWEyYy0xMWZjMzM0ODY"
	}
}
```

Se emite cuando una verificación de identidad está lista para ser completada.

Atributo | Tipo | Descripción
--------- | ----------- | -----------
language | string | Lenguaje con el cual se completará el proceso de identificación
reference | string | Campo libre. Útil para realizar búsquedas.
contractId | string | Id interno
documentNumber | string | Número de documento nacional de identificación
id | string | Identificador único de la verificación
accountId | string | Id de la cuenta que creó la verificación
createdAt | string | Fecha y hora de creación en formato ISO
startedAt | string | Fecha y hora en formato ISO del momento en que la verificación está lista para ser completada.
accountEmail | string | Email de la cuenta que creó la verificación
organizationId | string | Id de la organización en la que se creó la verificación
accountName | string | Nombre de la cuenta que creó la verificación
title | string | Título de la verificación
userEmail | string | Email del verificante en el cual recibirá el link de inicio del proceso
userPhone | string | Teléfono celular del verificante en el cual recibirá el link de inicio del proceso
userToken | string | Token con el cual se puede armar el link donde se realizará la verificación. Por ejemplo: https://sign.keynua.com/index.html?token={token}

### Propiedades de IdentityVerificationFinished

> Ejemplo de Body

```json
{
	"type": "IdentityVerificationFinished",
	"accountId": "00000000-0000-0000-0000-000000000000",
	"payload": {
        "language": "es",
        "reference": "12345678",
        "contractId": "00000000-0000-0000-0000-000000000000",
        "documentNumber": "12345678",
        "id": "00000000-0000-0000-0000-000000000000",
        "accountId": "00000000-0000-0000-0000-000000000000",
        "createdAt": "2020-01-01T00:00:00.000Z",
        "startedAt": "2020-01-01T00:00:00.000Z",
        "accountEmail": "account@mail.com",
        "organizationId": "00000000-0000-0000-0000-000000000000",
        "accountName": "Patrick Star",
        "title": "Identificación de 12345678",
        "userEmail": "user@mail.com",
        "userPhone": "23456789",
        "userToken": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9...ZlOWJiMC1hNmUzLTExZWItOWEyYy0xMWZjMzM0ODY",
		"userIdInfo": {
			"type": "pe-id",
			"idNumber": "12345678",
			"verificationDigit": "9",
			"names": "Juan",
			"lastName": "Perez Alvarez",
			"birthDate": "1992-11-20",
			"expirationDate": "2026-03-17"
			"address": "Some address",
		},
		"alerts": [
			{
				"type": "reniec",
				"data": {
					"code": "dniExpired",
					"userId": 0,
					"dni": "12345678"
				}
			}
		]
	}
}
```

Se emite cuando una verificación de identidad ha sido completada por la persona y ha finalizado correctamente.

Atributo | Tipo | Descripción
--------- | ----------- | -----------
language | string | Lenguaje con el cual se completará el proceso de identificación
reference | string | Campo libre. Útil para realizar búsquedas.
contractId | string | Id interno
documentNumber | string | Número de documento nacional de identificación
id | string | Identificador único de la verificación
accountId | string | Id de la cuenta que creó la verificación
createdAt | string | Fecha y hora de creación en formato ISO
startedAt | string | Fecha y hora en formato ISO del momento en que la verificación está lista para ser completada.
accountEmail | string | Email de la cuenta que creó la verificación
organizationId | string | Id de la organización en la que se creó la verificación
accountName | string | Nombre de la cuenta que creó la verificación
title | string | Título de la verificación
userEmail | string | Email del verificante en el cual recibirá el link de inicio del proceso
userPhone | string | Teléfono celular del verificante en el cual recibirá el link de inicio del proceso
userToken | string | Token con el cual se puede armar el link donde se realizará la verificación. Por ejemplo: https://sign.keynua.com/index.html?token={token}
userIdInfo | string | Información de identidad del firmante. De momento, esta información se devolverá solamente para Identificaciones Peruanas. La información de la dirección (address) se devolverá solamente si el usuario también envía la parte trasera del DNI. Con ID Perú, solo trae `type: "pe-id"`, el DNI confirmado en `idNumber` y el nombre que devuelve RENIEC en `names`. Apellidos, fecha de nacimiento, vigencia y dirección vienen en `null`. La dirección que lee el OCR en un escaneo 3D no llega en este campo, sino en `ocrData` del item, como en [OCR y Prueba de vida 3D](#ocr-y-prueba-de-vida-3d).
alerts | array | Arreglo de [Alertas](#propiedades-de-una-alerta) de la identificación.

### Propiedades de IdentityVerificationItemUpdated

> Ejemplo de Body

```json
{
	"type": "IdentityVerificationItemUpdated",
	"accountId": "00000000-0000-0000-0000-000000000000",
	"payload": {
        "language": "es",
        "reference": "12345678",
        "contractId": "00000000-0000-0000-0000-000000000000",
        "documentNumber": "12345678",
        "id": "00000000-0000-0000-0000-000000000000",
        "accountId": "00000000-0000-0000-0000-000000000000",
        "createdAt": "2020-01-01T00:00:00.000Z",
        "startedAt": "2020-01-01T00:00:00.000Z",
        "accountEmail": "account@mail.com",
        "organizationId": "00000000-0000-0000-0000-000000000000",
        "accountName": "Patrick Star",
        "title": "Identificación de 12345678",
        "userEmail": "user@mail.com",
        "userPhone": "23456789",
        "userToken": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9...ZlOWJiMC1hNmUzLTExZWItOWEyYy0xMWZjMzM0ODY",
        "item": {
            "id": 0,
            "reference": "signersemail",
            "state": "working",
            "version": 1,
            "stageIndex": 0,
            "type": "email",
            "title": "Mail de inicio de firma",
            "value": null
        }
	}
}
```

Se emite cuando un item de una verificación de identidad cambia de estado. Los estados pueden ser `working`, `success`, `error`.

Para los items `livenessinput`, incluida la [integridad documental](#integridad-del-documento-de-identidad), se utiliza este mismo evento. Consulta el [seguimiento de validaciones documentales](#seguimiento-de-validaciones-documentales) para ejemplos de procesamiento, rechazo y aprobación. El error y las instrucciones de reintento se encuentran en `payload.item.value`; no se incluye la evidencia técnica interna de la evaluación.

Atributo | Tipo | Descripción
--------- | ----------- | -----------
language | string | Lenguaje con el cual se completará el proceso de identificación
reference | string | Campo libre. Útil para realizar búsquedas.
contractId | string | Id interno
documentNumber | string | Número de documento nacional de identificación
id | string | Identificador único de la verificación
accountId | string | Id de la cuenta que creó la verificación
createdAt | string | Fecha y hora de creación en formato ISO
startedAt | string | Fecha y hora en formato ISO del momento en que la verificación está lista para ser completada.
accountEmail | string | Email de la cuenta que creó la verificación
organizationId | string | Id de la organización en la que se creó la verificación
accountName | string | Nombre de la cuenta que creó la verificación
title | string | Título de la verificación
userEmail | string | Email del verificante en el cual recibirá el link de inicio del proceso
userPhone | string | Teléfono celular del verificante en el cual recibirá el link de inicio del proceso
userToken | string | Token con el cual se puede armar el link donde se realizará la verificación. Por ejemplo: https://sign.keynua.com/index.html?token={token}
item | object | [Item](#propiedades-de-un-item) del contrato que ha cambiado de estado

### Propiedades de IdentityVerificationUserUpdated

> Ejemplo de Body

```json
{
	"type": "IdentityVerificationUserUpdated",
	"accountId": "00000000-0000-0000-0000-000000000000",
	"payload": {
		"language": "es",
		"reference": "12345678",
		"contractId": "00000000-0000-0000-0000-000000000000",
		"transactionId": "00000000-0000-0000-0000-000000000000",
		"documentNumber": "12345678",
		"id": "00000000-0000-0000-0000-000000000000",
		"accountId": "00000000-0000-0000-0000-000000000000",
		"createdAt": "2020-01-01T00:00:00.000Z",
		"startedAt": "2020-01-01T00:00:00.000Z",
		"accountEmail": "account@mail.com",
		"organizationId": "00000000-0000-0000-0000-000000000000",
		"accountName": "Patrick Star",
		"title": "Identificación de 12345678",
		"userEmail": "user@mail.com",
		"userPhone": "23456789",
		"userToken": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9...ZlOWJiMC1hNmUzLTExZWItOWEyYy0xMWZjMzM0ODY",
		"userStatus": "done"
	}
}
```

Se emite cuando la persona de una verificación de identidad ha completado todos sus elementos, sin esperar a que el proceso finalice completamente.

Atributo | Tipo | Descripción
--------- | ----------- | -----------
language | string | Lenguaje con el cual se completará el proceso de identificación
reference | string | Campo libre. Útil para realizar búsquedas.
contractId | string | Id interno
transactionId | string | Identificador de la transacción. Es el mismo valor que contractId
documentNumber | string | Número de documento nacional de identificación
id | string | Identificador único de la verificación
accountId | string | Id de la cuenta que creó la verificación
createdAt | string | Fecha y hora de creación en formato ISO
startedAt | string | Fecha y hora en formato ISO del momento en que la verificación está lista para ser completada.
accountEmail | string | Email de la cuenta que creó la verificación
organizationId | string | Id de la organización en la que se creó la verificación
accountName | string | Nombre de la cuenta que creó la verificación
title | string | Título de la verificación
userEmail | string | Email del verificante en el cual recibirá el link de inicio del proceso
userPhone | string | Teléfono celular del verificante en el cual recibirá el link de inicio del proceso
userToken | string | Token con el cual se puede armar el link donde se realizará la verificación. Por ejemplo: https://sign.keynua.com/index.html?token={token}
userStatus | string | Estado del usuario en la verificación. Puede ser `pending`, `working`, `error` o `done`

### Propiedades de OTPCreated

> Ejemplo de Body

```json
{
  "type": "OTPCreated",
  "accountId": "00000000-0000-0000-0000-000000000001",
  "payload": {
    "refId": "00000000-0000-0000-0000-000000000002",
    "userId": "0",
    "accountId": "00000000-0000-0000-0000-000000000001",
    "organizationId": "00000000-0000-0000-0000-000000000001",
    "reference": "Referencia",
    "userName": "Manuel Silva",
    "code": "55sm9z",
    "resendInSec": 480,
    "availableAttempts": 5,
    "language": "es",
    "metadata": {}
  }
}
```

Se emite cuando se envía un [OTP](#otp) de tipo webhook al usuario.

Atributo | Tipo | Descripción
--------- | ----------- | -----------
refId | string | Identificador único del contrato
userId | string | Identificador único del usuario en el contrato
accountId | string | Identificador único de la cuenta con la que se creó el contrato
organizationId | string | Identificador único de la organización con la que se creó el contrato
reference | string | Referencia del contrato
userName | string | El nombre del usuario
code | string | Código OTP generado
resendInSec | integer | En cuantos segundos se podrá solicitar el envío de un nuevo código
availableAttempts | integer | Cuantos intentos aún quedan disponibles
language | string | Lenguaje del contrato
metadata | object | Metadata del contrato

### Propiedades de un Usuario Webhook

```json
{
	"id": 0,
	"name": "John Doe",
	"email": "example@keynua.com",
	"phone": null,
	"ref": null,
	"groups": [
		"signers"
	],
	"customFieldsInfo": {
		"id": "11111111-1111-1111-1111-111111111111",
		"name": "Datos laborales",
		"fields": {
			"department": { "value": "Legal", "label": "Departamento" },
			"level": { "value": 5, "label": "Nivel" },
			"region": { "value": "north", "label": "Región" }
		}
	}
}
```

Atributo | Tipo | Descripción
--------- | ----------- | -----------
id | integer | Identificador único del usuario en el contrato
name | string | El nombre del usuario
email | string | El correo electrónico del usuario
phone | string | El teléfono del usuario
groups | array | Nombre de los grupos a los que pertenece el usuario
customFieldsInfo | object | `optional` [Campos personalizados](#campos-personalizados) del firmante. Snapshot (`id`, `name`, `fields`) enviado al crear el contrato. Si el usuario no tenía campos, el atributo no se incluye.

### Propiedades de un Documento Webhook

```json
{
	"name": "sample.pdf",
	"type": "application/pdf",
	"size": 3028,
	"url": "https..."
}
```

Atributo | Tipo | Descripción
--------- | ----------- | -----------
name | string | Nombre del documento
type | string | Tipo del documento en formato MIME
size | integer | Peso del documento en bytes
url | integer | Link del documento. **Expira en 12 horas**

### Propiedades de una Alerta

Atributo | Tipo | Descripción
--------- | ----------- | -----------
type | string | Tipo de alerta. **reniec**
data | object | Información de la alerta

La información de la alerta tiene las siguientes propiedades:

Atributo | Tipo | Descripción
--------- | ----------- | -----------
code | string | Codigo de la alerta. **dniExpired**
userId | integer | ID del usuario, para las identificaciones siempre es 0 ya que el flujo solo tiene un participante.
dni | string | Número del documento expirado

## Verificar Keynua Signature Webhook

```
SHA_256(requestPayloadAsString + ts + webHookSecret)
```

Si quieres verificar la integridad del payload y asegurarte de que Keynua es quién está golpeando tu API Webhook, debes verificar el Signature que envía Keynua en el header `X-Keynua-Webhook-Sig`

Para verificar este valor necesitas:

* El object payload del body `body.payload` como string
* El valor del header `X-Keynua-Webhook-TS`
* El valor del `secret` que obtuviste al crear el webhook

Luego de ello debes concatenar todos estos valores y aplicarle SHA256, el resultado debe ser el mismo que el valor del header `X-Keynua-Webhook-Sig`

<aside class="notice">Si el resultado de tu hash coincide con el que te enviamos, puedes tener la seguridad de que es Keynua quién envió la información a tu API y que la información no ha sido alterada en tránsito.</aside>

## Verificar Keynua Signature Webhook V2

```
SHA_256(webhookToken + ts + webHookSecret)
```

Si quieres verificar que Keynua es quien está golpeando tu API Webhook, debes verificar el SignatureV2 que envía Keynua en el header `X-Keynua-Webhook-SigV2`

Para verificar este valor necesitas:

* El valor del header `X-Keynua-Webhook-Token`
* El valor del header `X-Keynua-Webhook-TS`
* El valor del `secret` que obtuviste al crear el webhook

Luego de ello debes concatenar todos estos valores y aplicarle SHA256, el resultado debe ser el mismo que el valor del header `X-Keynua-Webhook-SigV2`

<aside class="notice">Si el resultado de tu hash coincide con el que te enviamos, puedes tener la seguridad de que es Keynua quién envió la información a tu API.</aside>
