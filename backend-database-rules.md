---
inclusion: fileMatch
fileMatchPattern: ["src/services/**/*.ts", "src/repositories/**/*.ts", "prisma/schema.prisma"]
---

# Aura Portal: Backend & Database Standards
**Proyecto:** Aura Partner Validation Portal (MVP)
**Alcance:** Reglas estrictas para la capa de servidor, lógica de negocio (Scoring) y persistencia de datos.

## 1. Tech Stack & Herramientas
* **Entorno:** Node.js (vía Next.js App Router Server-Side).
* **Base de Datos:** SQLite (Embebida y transaccional, ideal para el MVP local).
* **ORM:** Prisma ORM.
* **Validación de Datos (DTOs):** Zod.

## 2. Arquitectura de Capas (Layered Architecture)
Queda estrictamente prohibido escribir lógica de negocio dentro de los Route Handlers (`app/api/...`) o en los Server Actions directamente. Se debe seguir este flujo:

1.  **Capa de Transporte (API Routes / Server Actions):** Solo recibe la petición HTTP, llama a Zod para validar el *payload* entrante y delega el trabajo al Service.
2.  **Capa de Servicio (Lógica de Negocio):** Directorio `src/services/`. Aquí vive el `RiskAssessmentService`. Toma decisiones, aplica reglas de compliance y calcula el score. No sabe que existe HTTP o React.
3.  **Capa de Acceso a Datos (Repository/Prisma):** Directorio `src/repositories/` o acceso directo encapsulado vía Prisma Client. Solo ejecuta operaciones CRUD.

* **Transacciones Atómicas (ACID):** Cualquier operación de escritura que afecte a más de una tabla (ej. Crear un `Partner` y simultáneamente generar su primer `RiskAssessment`) debe ejecutarse obligatoriamente dentro de una transacción (`Prisma.$transaction`). Si falla una inserción, se debe hacer *rollback* de toda la operación.
* **Idempotencia en Mutaciones:** Los endpoints o Server Actions que modifican el estado (ej. "Aprobar Partner") deben ser diseñados de forma idempotente. Si el cliente envía la misma petición de aprobación dos veces por un error de red, el backend no debe duplicar registros ni lanzar excepciones fatales; debe devolver el estado ya actualizado.

## 3. Modelado de Datos (Prisma Schema)
El esquema de la base de datos (`schema.prisma`) debe cumplir con los siguientes estándares de auditoría:
* **Llaves Primarias:** Usar UUIDs (`String @id @default(uuid())`) en lugar de IDs auto-incrementales enteros para evitar enumeración de entidades.
* **Trazabilidad (Audit Trail):** Toda tabla crítica (`Partner`, `RiskAssessment`) debe incluir obligatoriamente los campos `createdAt` y `updatedAt`.
* **Integridad Relacional:** Un `Partner` tiene una relación de uno-a-muchos (1:N) con `RiskAssessment`. Nunca se debe borrar un registro de evaluación de riesgo (Soft Delete o inmutabilidad preferida).
* **Paginación Obligatoria:** Queda estrictamente prohibido crear repositorios que devuelvan colecciones completas de la base de datos (ej. `prisma.partner.findMany()` sin límites). Toda consulta de listados debe implementar paginación (Offset/Limit o por Cursor) desde el primer día para prevenir desbordamientos de memoria (OOM).
* **Gestión de Esquemas (Migrations):** El agente no debe modificar la estructura de la base de datos manualmente. Todo cambio en el modelo debe generar un archivo de migración inmutable (`prisma migrate dev`) para mantener el control de versiones de la base de datos.

## 4. El Motor de Riesgo (Risk Engine)
El cálculo de riesgo es el corazón de Aura. Debe ser determinista y puro (fácil de testear):
* **Aislamiento:** La función que calcula el riesgo (`calculateRiskScore`) debe recibir parámetros primitivos o interfaces tipadas, y devolver un enum (`LOW`, `MEDIUM`, `HIGH`) junto con un array de `reasons` (las razones de esa calificación).
* **Cero Llamadas a DB en el Cálculo:** El motor de riesgo no consulta la base de datos. El Service consulta la DB, extrae los datos del proveedor y se los pasa a la función matemática/lógica de riesgo.

## 5. Seguridad y Manejo de Errores (Backend)
* **Sanitización de ORM:** Usar siempre los métodos del cliente de Prisma. Queda prohibido usar `Prisma.$queryRaw` con concatenación de strings para evitar inyecciones SQL.
* **Centralización de Errores:** Si el Service lanza un error (ej. `PartnerNotFoundError` o `ValidationError`), la Capa de Transporte debe capturarlo en un bloque `try/catch` y devolver una respuesta HTTP estandarizada (ej. 400 Bad Request, 404 Not Found, 500 Internal Error) sin exponer el *Stack Trace*.
* **Validación de Entorno (Fail-Fast):** El backend debe validar estrictamente las variables de entorno (`process.env`) en el arranque de la aplicación utilizando Zod. Si falta una variable crítica (ej. `DATABASE_URL` o claves de encriptación), la aplicación debe detener su ejecución inmediatamente (Fail-Fast) en lugar de fallar silenciosamente en tiempo de ejecución.
* **Protección de Consultas (Query Limits):** Para evitar ataques de denegación de servicio a nivel de base de datos (DoS), las consultas complejas no deben exceder un nivel máximo de profundidad relacional (joins/includes en Prisma limitados a 2 niveles máximos).

## 6. Observabilidad y Auditoría
* **Logs Estructurados (JSON):** Queda prohibido el uso de `console.log()` genérico. Se debe utilizar un sistema de logging estructurado (ej. Pino o Winston) donde cada evento registre: `timestamp`, `correlationId`, `level`, y el `context` (nunca incluyendo PII).
* **Audit Trail de Negocio:** Toda mutación crítica, especialmente los cambios en el nivel de riesgo de un proveedor, debe escribir un registro inmutable en una tabla `AuditLog` (Quién hizo el cambio, Cuándo, Valor Anterior, Valor Nuevo). Esto es innegociable para el cumplimiento normativo en los sectores financiero y farmacéutico.