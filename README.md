# Taller Semana 11 - Smart Campus Request Router

## 1. Nombre del taller

Taller Semana 11 - Smart Campus Request Router.

## 2. Integrantes del grupo

- Gabriel Argüello.
- Joaquín Chacón.
- Joel Ibarra.
- Junior Espín.
- Andrés Jiménez.

## 3. Descripción del problema de integración

La institución educativa recibe solicitudes estudiantiles desde diferentes canales digitales. Todas las solicitudes llegan inicialmente a una cola común llamada `campus.requests.in`.

El problema de integración consiste en que no todas las solicitudes deben ser procesadas por el mismo sistema. Por esta razón, la solución debe recibir mensajes desde la cola de entrada, transformar el mensaje externo a un formato canónico interno y enrutarlo hacia una cola destino según el tipo de solicitud.

Además, los mensajes no reconocidos o inválidos deben enviarse a una cola de revisión manual.

## 4. Diagrama del flujo

```text
campus.requests.in
        |
        v
[ Message Translator ]
        |
        v
[ Content-Based Router ]
        |
        |--> campus.admissions.queue
        |--> campus.payments.queue
        |--> campus.support.queue
        |--> campus.academic.queue
        |--> campus.manual-review.queue
```

Diagrama elaborado del flujo de integración:

![Diagrama del flujo de integración](evidencias/diagrama-de-flujo-integracion.png)

## 5. Tecnologías utilizadas

- Java 17 o superior.
- Spring Boot.
- Apache Camel.
- RabbitMQ.
- Docker.
- Maven.
- Jackson.
- jq para publicación automática de mensajes de prueba.

## 6. Instrucciones para ejecutar RabbitMQ

Desde la raíz del proyecto, ejecutar:

```bash
docker compose up -d
```

Verificar que el contenedor esté corriendo:

```bash
docker ps
```

Ingresar a RabbitMQ Management UI desde el navegador:

```text
http://localhost:15672
```

Credenciales:

```text
Usuario: guest
Contraseña: guest
```

## 7. Instrucciones para configurar exchange, colas y bindings

Desde la raíz del proyecto, dar permisos de ejecución al script:

```bash
chmod +x scripts/setup-rabbitmq.sh
```

Ejecutar el script:

```bash
./scripts/setup-rabbitmq.sh
```

El script crea el exchange `campus.exchange`, las colas requeridas y los bindings con las routing keys correspondientes.

Colas creadas:

- `campus.requests.in`
- `campus.admissions.queue`
- `campus.payments.queue`
- `campus.support.queue`
- `campus.academic.queue`
- `campus.manual-review.queue`

## 8. Instrucciones para ejecutar la aplicación

Compilar el proyecto:

```bash
mvn clean package
```

Ejecutar la aplicación:

```bash
mvn spring-boot:run
```

La aplicación debe quedar en ejecución. En la consola deben aparecer logs de Apache Camel indicando que la ruta `smart-campus-request-router` fue iniciada.

## 9. Instrucciones para publicar mensajes de prueba

Abrir una segunda terminal en la raíz del proyecto.

Dar permisos de ejecución al script:

```bash
chmod +x scripts/publish-messages.sh
```

Ejecutar el script:

```bash
./scripts/publish-messages.sh
```

Este script publica mensajes de prueba en la cola de entrada `campus.requests.in` mediante el exchange `campus.exchange`.

El script requiere tener instalado `jq`.

Si no se tiene `jq` o se presentan problemas de codificación al publicar mensajes con caracteres acentuados, se puede publicar manualmente desde RabbitMQ Management UI:

1. Ingresar a `http://localhost:15672`.
2. Ir a la pestaña `Exchanges`.
3. Seleccionar `campus.exchange`.
4. Ir a la sección `Publish message`.
5. En `Routing key`, escribir `campus.requests.in`.
6. En `Payload`, pegar uno de los mensajes JSON.
7. Presionar `Publish message`.

## 10. Tabla con reglas de enrutamiento

| Valor de `request_type` | Cola destino |
| --- | --- |
| `ADMISSION` | `campus.admissions.queue` |
| `PAYMENT` | `campus.payments.queue` |
| `SUPPORT` | `campus.support.queue` |
| `ACADEMIC` | `campus.academic.queue` |
| Otro valor | `campus.manual-review.queue` |
| Mensaje inválido | `campus.manual-review.queue` |

## 11. Explicación del Message Translator

El patrón Message Translator se implementa en la clase `CanonicalRequestTranslator`.

Este componente recibe el mensaje externo publicado en `campus.requests.in`, valida que existan los campos obligatorios y transforma el mensaje al modelo canónico interno.

Mensaje externo:

```json
{
  "request_id": "REQ-1001",
  "student_name": "Ana Pérez",
  "student_document": "1712345678",
  "request_type": "ADMISSION",
  "channel": "web",
  "created_at": "2026-06-10T10:30:00"
}
```

Mensaje canónico:

```json
{
  "requestId": "REQ-1001",
  "student": {
    "fullName": "Ana Pérez",
    "document": "1712345678"
  },
  "type": "ADMISSION",
  "sourceChannel": "web",
  "createdAt": "2026-06-10T10:30:00"
}
```

Si el mensaje no tiene todos los campos obligatorios, se genera un mensaje canónico de error con estado `INVALID` y se envía a revisión manual.

## 12. Explicación del Content-Based Router

El patrón Content-Based Router se implementa en la clase `CampusRequestRoute`.

Después de transformar el mensaje, la ruta Camel evalúa el valor de la propiedad `requestType` y decide a qué cola debe enviar el mensaje.

El bloque de decisión se implementa con `.choice()`, `.when()` y `.otherwise()`.

Reglas implementadas:

- `ADMISSION` se enruta a `campus.admissions.queue`.
- `PAYMENT` se enruta a `campus.payments.queue`.
- `SUPPORT` se enruta a `campus.support.queue`.
- `ACADEMIC` se enruta a `campus.academic.queue`.
- Cualquier otro valor o mensaje inválido se enruta a `campus.manual-review.queue`.

## 13. Explicación del modelo canónico

El modelo canónico es una representación interna común que permite desacoplar el formato externo recibido desde los productores del formato utilizado internamente por la institución.

En este taller, el modelo canónico definido es:

```json
{
  "requestId": "REQ-1001",
  "student": {
    "fullName": "Ana Pérez",
    "document": "1712345678"
  },
  "type": "ADMISSION",
  "sourceChannel": "web",
  "createdAt": "2026-06-10T10:30:00"
}
```

Transformaciones realizadas:

| Campo original | Campo canónico |
| --- | --- |
| `request_id` | `requestId` |
| `student_name` | `student.fullName` |
| `student_document` | `student.document` |
| `request_type` | `type` |
| `channel` | `sourceChannel` |
| `created_at` | `createdAt` |

## 14. Evidencias de ejecución

### 14.1 Contenedor RabbitMQ ejecutándose

![Contenedor RabbitMQ ejecutándose](evidencias/01-contenedor-rabbitmq.png)

### 14.2 RabbitMQ Management UI

![RabbitMQ Management UI](evidencias/02-rabbitmq-management-ui.png)

### 14.3 Exchange `campus.exchange`

![Exchange campus.exchange](evidencias/03-exchange-campus.png)

### 14.4 Colas creadas

![Colas creadas](evidencias/04-colas-creadas.png)

### 14.5 Mensaje publicado en `campus.requests.in`

![Mensaje publicado en campus.requests.in](evidencias/05-mensaje-publicado-requests-in.png)

### 14.6 Mensaje transformado en `campus.admissions.queue`

![Mensaje transformado en campus.admissions.queue](evidencias/06-mensaje-transformado-admissions.png)

### 14.7 Mensaje transformado en `campus.payments.queue`

![Mensaje transformado en campus.payments.queue](evidencias/07-mensaje-transformado-payments.png)

### 14.8 Mensaje transformado en `campus.support.queue`

![Mensaje transformado en campus.support.queue](evidencias/08-mensaje-transformado-support.png)

### 14.9 Mensaje transformado en `campus.academic.queue`

![Mensaje transformado en campus.academic.queue](evidencias/09-mensaje-transformado-academic.png)

### 14.10 Mensaje no reconocido en `campus.manual-review.queue`

![Mensaje no reconocido en campus.manual-review.queue](evidencias/10-mensaje-no-reconocido-manual-review.png)

### 14.11 Mensaje inválido en `campus.manual-review.queue`

![Mensaje inválido en campus.manual-review.queue](evidencias/11-mensaje-invalido-manual-review.png)

### 14.12 Logs de Apache Camel

![Logs de Apache Camel](evidencias/12-logs-apache-camel.png)

Resultado esperado en RabbitMQ después de ejecutar las pruebas:

| Cola | Mensajes esperados |
| --- | --- |
| `campus.requests.in` | 0 |
| `campus.admissions.queue` | 1 |
| `campus.payments.queue` | 1 |
| `campus.support.queue` | 1 |
| `campus.academic.queue` | 1 |
| `campus.manual-review.queue` | 2 |

## 15. Problemas encontrados y cómo los resolvieron

Durante la ejecución del script `scripts/publish-messages.sh` en Windows con Git Bash, los mensajes que contenían caracteres acentuados fueron rechazados por RabbitMQ con la respuesta:

```json
{
  "error": "bad_request",
  "reason": "not_json"
}
```

Esto ocurrió al publicar mensajes con nombres como `Ana Pérez`, `Luis Gómez` y `María Sánchez`.

Para resolverlo sin modificar la lógica de integración, se utilizó la alternativa indicada en la guía: publicar manualmente los mensajes desde RabbitMQ Management UI, usando el exchange `campus.exchange`, la routing key `campus.requests.in` y el payload JSON correspondiente.

De esta forma se verificó que la aplicación Camel transformó y enrutó correctamente los mensajes hacia las colas esperadas.

La validación funcional se completó usando el proceso manual del Paso 12 para los mensajes con caracteres acentuados. Después de publicar manualmente los mensajes `ADMISSION`, `PAYMENT` y `LIBRARY`, RabbitMQ mostró la distribución esperada:

| Cola | Mensajes |
| --- | --- |
| `campus.requests.in` | 0 |
| `campus.admissions.queue` | 1 |
| `campus.payments.queue` | 1 |
| `campus.support.queue` | 1 |
| `campus.academic.queue` | 1 |
| `campus.manual-review.queue` | 2 |

## 16. Reflexión técnica final

El taller permite evidenciar cómo una solución de integración basada en mensajería puede desacoplar a los productores de mensajes de los sistemas consumidores.

El productor solo publica solicitudes en una cola de entrada común, mientras que Apache Camel se encarga de transformar el mensaje al modelo canónico y enrutarlo según el contenido.

El patrón Message Translator reduce el acoplamiento entre formatos externos e internos, porque permite adaptar el mensaje recibido sin exigir que todos los productores conozcan el modelo interno de la institución.

El patrón Content-Based Router permite centralizar la lógica de decisión en la capa de integración. Esto evita que cada productor tenga que conocer todas las colas destino y las reglas de negocio asociadas.

Esta solución se puede extender agregando nuevas reglas de enrutamiento, nuevas colas destino y nuevos casos de prueba, manteniendo la cola de entrada común y el modelo canónico como puntos centrales de integración.

Una limitación de la solución actual es que la validación se concentra en verificar campos obligatorios, pero no valida reglas adicionales como formato de fechas, longitud de documentos o valores permitidos para el canal de origen. Además, si se publica un contenido que no sea JSON válido, sería conveniente fortalecer el manejo de errores para enviarlo a revisión manual con una razón específica.

Como mejora futura, se podría agregar un manejo de excepciones más detallado en el traductor, estandarizar los mensajes de error, agregar pruebas automatizadas y definir una estrategia formal para versionar el modelo canónico cuando aparezcan nuevos requerimientos.

## 17. Cambios necesarios para soportar SCHOLARSHIP

Para soportar formalmente un nuevo tipo de solicitud `SCHOLARSHIP`, serían necesarios los siguientes cambios:

1. Crear una nueva cola, por ejemplo `campus.scholarship.queue`.
2. Crear un binding en RabbitMQ para asociar la nueva cola con `campus.exchange`.
3. Agregar una nueva condición en el Content-Based Router para enrutar `SCHOLARSHIP` hacia `campus.scholarship.queue`.
4. Agregar pruebas para el nuevo tipo de mensaje.

Con estos cambios, el nuevo tipo de solicitud dejaría de enviarse a `campus.manual-review.queue` y pasaría a tener una cola destino formal dentro del flujo de integración.

## 18. Preguntas y respuestas de investigación previa

### 18.1 Content-Based Router

**¿Qué problema resuelve este patrón?**

El patrón Content-Based Router resuelve el problema de enviar mensajes a distintos destinos según su contenido, sin que los productores deban conocer todas las colas existentes. En este taller, todos los mensajes llegan primero a `campus.requests.in`, y la ruta Camel decide automáticamente si una solicitud debe ir a admisiones, pagos, soporte, procesos académicos o revisión manual.

**¿Por qué es mejor que el productor no conozca todos los posibles destinos?**

Es mejor porque reduce el acoplamiento. Los canales productores solo publican en la cola de entrada y no necesitan conocer la topología completa de RabbitMQ. Si en el futuro se agrega una nueva cola o cambia una regla de enrutamiento, el ajuste se realiza en la capa de integración, no en todos los productores.

**¿Qué campo del mensaje se utilizará como criterio de decisión en este taller?**

El criterio de decisión es el tipo de solicitud. El mensaje externo trae el campo `request_type`, el traductor lo convierte al campo canónico `type` y además guarda su valor en la propiedad de intercambio `requestType`. La ruta Camel evalúa esa propiedad para decidir la cola destino.

### 18.2 Message Translator

**¿Qué problema resuelve este patrón?**

El patrón Message Translator resuelve la incompatibilidad entre formatos de datos usados por distintos sistemas. En este taller, los mensajes externos llegan en una estructura plana con nombres en `snake_case`, mientras que el formato interno esperado usa un modelo canónico en `camelCase` y con el estudiante agrupado dentro del objeto `student`.

**¿Por qué dos sistemas pueden necesitar formatos distintos para representar la misma información?**

Dos sistemas pueden representar la misma información de forma distinta porque fueron diseñados en contextos diferentes, con tecnologías, convenciones y modelos de dominio propios. Por ejemplo, un formulario web puede enviar campos planos, mientras que un servicio interno puede trabajar mejor con objetos jerárquicos.

**¿Qué transformación concreta se realizará en este taller?**

La transformación convierte el mensaje externo al modelo canónico interno:

| Campo original | Campo canónico |
| --- | --- |
| `request_id` | `requestId` |
| `student_name` | `student.fullName` |
| `student_document` | `student.document` |
| `request_type` | `type` |
| `channel` | `sourceChannel` |
| `created_at` | `createdAt` |

Además, el traductor valida que los campos obligatorios existan y no estén vacíos. Si falta información, marca el mensaje como `INVALID` para que sea enviado a `campus.manual-review.queue`.

### 18.3 Canonical Data Model

**¿Qué es un modelo canónico?**

Un modelo canónico es un formato común e interno que funciona como lenguaje compartido entre los sistemas integrados. Permite que los consumidores trabajen con una estructura uniforme sin depender del formato original de cada productor.

**¿Por qué puede reducir el acoplamiento entre sistemas?**

Reduce el acoplamiento porque evita que cada consumidor dependa directamente del formato de cada productor. Si cambia el formato externo, solo se ajusta el traductor correspondiente, mientras que el modelo interno y los consumidores pueden mantenerse estables.

**¿Cuál es el modelo canónico definido para este taller?**

El modelo canónico definido es:

```json
{
  "requestId": "REQ-1001",
  "student": {
    "fullName": "Ana Pérez",
    "document": "1712345678"
  },
  "type": "ADMISSION",
  "sourceChannel": "web",
  "createdAt": "2026-06-10T10:30:00"
}
```

Este es el formato que reciben las colas destino después de la transformación.

### 18.4 RabbitMQ

**¿Qué es una cola en RabbitMQ?**

Una cola en RabbitMQ es un espacio donde los mensajes quedan almacenados hasta que un consumidor los procese. En este taller, cada cola representa un destino especializado, como admisiones, pagos, soporte, solicitudes académicas o revisión manual.

**¿Qué diferencia existe entre exchange, queue y routing key?**

El `exchange` es el punto donde se publican los mensajes. La `routing key` es la clave usada para decidir hacia dónde se enruta el mensaje. La `queue` es el destino donde el mensaje queda almacenado. En este taller se usa un exchange directo llamado `campus.exchange`, que enruta los mensajes hacia la cola cuyo binding coincide con la routing key.

**¿Cómo se puede verificar que un mensaje llegó correctamente a una cola?**

Se puede verificar desde RabbitMQ Management UI en la pestaña `Queues and Streams`. Al abrir una cola, se usa la sección `Get messages`, se coloca `1` en el campo de cantidad y se presiona `Get Message(s)`. El mensaje debe aparecer en formato canónico, lo que permite confirmar que la transformación y el enrutamiento funcionaron correctamente.

## 19. Preguntas de reflexión

**¿Qué problema resuelve el patrón Message Translator en este taller?**

El patrón Message Translator resuelve la incompatibilidad entre el formato externo de los mensajes y el formato interno esperado por la institución. En este taller, los productores envían datos en una estructura plana con campos en `snake_case`, mientras que la solución interna trabaja con un modelo canónico en `camelCase` y con el estudiante agrupado en el objeto `student`. La clase `CanonicalRequestTranslator` centraliza esa traducción antes de que el mensaje llegue a cualquier cola destino.

**¿Qué problema resuelve el patrón Content-Based Router en este taller?**

El patrón Content-Based Router resuelve el problema de dirigir automáticamente cada solicitud hacia la cola correcta según su contenido. Todos los mensajes ingresan por `campus.requests.in`, y la ruta Camel decide si deben ir a admisiones, pagos, soporte, solicitudes académicas o revisión manual. Así se evita que cada productor tenga que conocer todas las colas destino.

**¿Por qué primero se transforma el mensaje y luego se enruta?**

Primero se transforma porque el enrutamiento debe basarse en el modelo canónico, no en el formato externo. El mensaje original trae `request_type`, pero después de la traducción el campo interno es `type` y su valor se guarda como propiedad `requestType`. Esto permite que el router dependa de una estructura normalizada y que cualquier cambio en el formato externo afecte solo al traductor.

**¿Qué pasaría si cada productor tuviera que conocer todas las colas destino?**

Se generaría un acoplamiento fuerte entre los productores y la infraestructura de mensajería. Cada canal tendría que conocer todas las colas y mantener su propia lógica de decisión. Si se agrega una nueva cola o cambia una regla de enrutamiento, habría que modificar todos los productores, aumentando el costo de mantenimiento y el riesgo de inconsistencias.

**¿Qué ventaja tiene usar un modelo canónico interno?**

El modelo canónico reduce el acoplamiento porque define un contrato común para los mensajes internos. Si cambia el formato de un productor, solo debe ajustarse el traductor correspondiente. Las colas destino y los consumidores pueden seguir trabajando con la misma estructura, lo que facilita mantenimiento, trazabilidad, monitoreo y evolución del sistema.

**¿Qué limitaciones tiene esta solución?**

La solución actual tiene reglas de enrutamiento codificadas en `CampusRequestRoute.java`, por lo que agregar nuevos tipos requiere modificar y recompilar la aplicación. También tiene validación básica de campos, pero no valida reglas más profundas como formatos de fecha o valores permitidos. Además, los mensajes inválidos y no reconocidos se envían a la misma cola de revisión manual, sin una clasificación más detallada del error.

**¿Cómo se podría mejorar el manejo de errores?**

Se podría agregar manejo de excepciones en Camel con `onException()` para capturar errores específicos, como problemas de parseo o validación, y enviarlos a colas diferenciadas como `campus.parse-error.queue` o `campus.validation-error.queue`. También se podría configurar un Dead Letter Exchange en RabbitMQ y agregar headers como `x-error-reason` o `x-original-queue` para facilitar diagnóstico y reprocesamiento.

**¿Qué cambios serían necesarios para soportar el nuevo tipo de solicitud SCHOLARSHIP?**

Se requeriría crear una nueva cola, por ejemplo `campus.scholarship.queue`, y agregar su binding en `campus.exchange` con la routing key correspondiente. También habría que añadir una nueva condición en el bloque `.choice()` de `CampusRequestRoute.java` para enrutar `SCHOLARSHIP` hacia esa cola y agregar un mensaje de prueba en `publish-messages.sh` para validar el nuevo flujo.

**¿Qué riesgos tendría colocar toda la lógica de decisión en el productor del mensaje?**

El principal riesgo es el acoplamiento fuerte y la duplicación de lógica en múltiples productores. Si cada canal implementa sus propias reglas de enrutamiento, cualquier cambio en las colas o en los tipos de solicitud debe replicarse en todos ellos. Esto aumenta el riesgo de inconsistencias, versiones desactualizadas y errores operativos.

**¿Cómo se relaciona este taller con una arquitectura orientada a eventos?**

El taller aplica principios de una arquitectura orientada a eventos porque cada solicitud publicada en `campus.requests.in` representa un evento generado por un canal digital. Los productores no conocen a los consumidores ni esperan una respuesta directa; publican el evento en RabbitMQ y Apache Camel se encarga de transformarlo y enrutarlo de forma asíncrona. Esto permite desacoplamiento entre emisores y receptores, y facilita extender el sistema con nuevos consumidores o tipos de solicitud.
