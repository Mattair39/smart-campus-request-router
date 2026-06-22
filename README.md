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

Evidencias requeridas:

1. Contenedor RabbitMQ ejecutándose.
2. RabbitMQ Management UI disponible en `http://localhost:15672`.
3. Exchange `campus.exchange` creado.
4. Colas creadas:
   - `campus.requests.in`
   - `campus.admissions.queue`
   - `campus.payments.queue`
   - `campus.support.queue`
   - `campus.academic.queue`
   - `campus.manual-review.queue`
5. Mensaje publicado en `campus.requests.in`.
6. Mensaje transformado en `campus.admissions.queue`.
7. Mensaje transformado en `campus.payments.queue`.
8. Mensaje transformado en `campus.support.queue`.
9. Mensaje transformado en `campus.academic.queue`.
10. Mensaje no reconocido en `campus.manual-review.queue`.
11. Mensaje inválido en `campus.manual-review.queue`.
12. Logs de Apache Camel mostrando recepción, transformación y enrutamiento.

Resultado esperado en RabbitMQ después de ejecutar las pruebas:

| Cola | Mensajes esperados |
| --- | --- |
| `campus.requests.in` | 0 |
| `campus.admissions.queue` | 1 |
| `campus.payments.queue` | 1 |
| `campus.support.queue` | 1 |
| `campus.academic.queue` | 1 |
| `campus.manual-review.queue` | 2 |

Las capturas de pantalla pueden incluirse directamente en este apartado usando formato Markdown, por ejemplo:

```markdown
![Contenedor RabbitMQ ejecutándose](ruta/de/la/captura.png)
```

Para mantener la evidencia organizada, se recomienda incluir capturas de:

- RabbitMQ ejecutándose en Docker.
- Exchange `campus.exchange`.
- Listado de colas creadas.
- Mensaje transformado en `campus.admissions.queue`.
- Mensaje transformado en `campus.payments.queue`.
- Mensaje transformado en `campus.support.queue`.
- Mensaje transformado en `campus.academic.queue`.
- Mensaje no reconocido en `campus.manual-review.queue`.
- Mensaje inválido en `campus.manual-review.queue`.
- Logs de Apache Camel.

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
