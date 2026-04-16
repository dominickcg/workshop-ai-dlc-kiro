# Aura MVP: Requirements Specification
**Producto:** Aura Partner Validation Portal (Smart Onboarding & Risk Assessment Engine)
**Objetivo del MVP:** Portal B2B interno para capturar datos de nuevos socios comerciales, ejecutar un motor de reglas de compliance y determinar su nivel de riesgo de forma automatizada.

## 1. Introduction
Este documento define el alcance del Minimum Viable Product (MVP) para el portal de validación de Aura. El sistema permitirá a los analistas de cumplimiento ingresar la información fiscal y financiera de un prospecto (Partner) y obtener una calificación de riesgo inmediata, respaldada por un registro inmutable en la base de datos (SQLite). Todo el desarrollo debe adherirse estrictamente a los "Aura Steering Docs".

## 2. Glossary
* **Partner:** Entidad legal (empresa) que se somete a evaluación.
* **Tax ID (RUC):** Identificador fiscal único de la empresa (formato numérico de 11 dígitos).
* **Risk Score:** Clasificación de riesgo calculada. Valores posibles: `LOW`, `MEDIUM`, `HIGH`.
* **Reason Code:** Justificación legible por humanos que explica por qué se asignó un Risk Score específico.

## 3. Requirements

### REQ-01: Smart Partner Data Capture
**User Story:** Como Analista de Cumplimiento, quiero un formulario web intuitivo para ingresar los datos del prospecto, de modo que pueda solicitar su evaluación de riesgo sin cometer errores de formato.

**Acceptance Criteria:**
1. **[Ubiquitous]** El sistema deberá presentar un formulario con los siguientes campos obligatorios: `companyName` (texto), `taxId` (texto numérico), `sector` (selector: Tecnología, Construcción, Retail, Finanzas), y `annualRevenue` (numérico).
2. **[Event-driven]** **Cuando** el usuario ingresa datos en el campo `taxId`, el sistema deberá restringir la entrada exclusivamente a números y limitar la longitud a 11 caracteres.
3. **[Event-driven]** **Cuando** el usuario envía el formulario con datos inválidos (ej. campos vacíos o `taxId` incompleto), el sistema deberá mostrar mensajes de error semánticos debajo de cada campo afectados sin recargar la página (vía Zod).
4. **[State-driven]** **Mientras** el formulario está esperando la respuesta del servidor (Server Action), el sistema deberá deshabilitar el botón de envío y mostrar un estado de carga (ej. spinner y texto "Evaluando...").

### REQ-02: Automated Risk Assessment Engine
**User Story:** Como Oficial de Cumplimiento, quiero que el sistema calcule automáticamente el nivel de riesgo del Partner basándose en su sector y facturación, para asegurar que aplicamos la matriz de riesgo corporativa sin sesgos humanos.

**Acceptance Criteria:**
1. **[Event-driven]** **Cuando** el sistema recibe un payload válido de Partner (vía Server Action), el sistema deberá ejecutar el motor de riesgo (Service Layer) de forma aislada de la interfaz HTTP.
2. **[Complex]** **Cuando** el sector del Partner es "Construcción" **y** su `annualRevenue` es mayor a 1,000,000, el sistema deberá asignar un Risk Score de `HIGH` y generar el Reason Code: "Sector de alto riesgo con facturación crítica".
3. **[Complex]** **Cuando** el sector del Partner es "Finanzas", el sistema deberá asignar un Risk Score de `HIGH` y generar el Reason Code: "Entidad financiera sujeta a escrutinio estricto".
4. **[Complex]** **Cuando** el sector del Partner es "Tecnología" **o** "Retail" **y** su `annualRevenue` es menor o igual a 1,000,000, el sistema deberá asignar un Risk Score de `LOW` y generar el Reason Code: "Parámetros estándar de bajo riesgo".
5. **[Ubiquitous]** El sistema deberá asignar un Risk Score de `MEDIUM` a cualquier Partner que no cumpla con las condiciones anteriores.
6. **[Event-driven]** **Cuando** el cálculo de riesgo finaliza, el sistema deberá persistir el Partner y su RiskAssessment en la base de datos (Prisma/SQLite) en una sola transacción atómica.

### REQ-03: Risk Result Presentation
**User Story:** Como Analista de Cumplimiento, quiero ver el resultado de la evaluación de forma clara y visual en la pantalla, para poder tomar una decisión inmediata sobre el onboarding del socio.

**Acceptance Criteria:**
1. **[Event-driven]** **Cuando** el motor de riesgo devuelve la evaluación exitosa, el sistema deberá limpiar el formulario y mostrar una "Risk Score Card" en la interfaz de usuario.
2. **[State-driven]** **Mientras** el Risk Score sea `HIGH`, el sistema deberá renderizar la tarjeta o el badge del estado utilizando el color de alerta corporativo (`bg-red-500` text).
3. **[State-driven]** **Mientras** el Risk Score sea `MEDIUM`, el sistema deberá renderizar la tarjeta utilizando el color de precaución (`bg-yellow-500` text).
4. **[State-driven]** **Mientras** el Risk Score sea `LOW`, el sistema deberá renderizar la tarjeta utilizando el color de aprobación (`bg-emerald-500` text).
5. **[Ubiquitous]** El sistema deberá mostrar visiblemente el "Reason Code" generado por el motor dentro de la Risk Score Card para garantizar la transparencia de la decisión.

### REQ-04: Idempotency & Duplicate Prevention
**User Story:** Como Analista de Cumplimiento, quiero que el sistema evite crear evaluaciones duplicadas para un mismo RUC de forma consecutiva, para mantener la integridad de los datos de auditoría y evitar falsas alertas en el sistema central.

**Acceptance Criteria:**
1. **[Event-driven]** **Cuando** el usuario envía el formulario con un `taxId` que ya cuenta con una evaluación registrada en la base de datos, el sistema deberá interceptar la solicitud antes de ejecutar el motor de riesgo.
2. **[State-driven]** **Mientras** el sistema consulta el `PartnerRepository` para validar la existencia del RUC, la transacción de escritura deberá mantenerse en pausa.
3. **[Event-driven]** **Cuando** se detecta que el `taxId` ya existe, el sistema deberá rechazar la operación y devolver un error semántico a la interfaz: "Este RUC ya fue evaluado previamente. Por favor, consulte el historial."
4. **[Optional]** **Si** el negocio requiere re-evaluar un RUC existente, el sistema deberá actualizar el registro en lugar de crear un duplicado, manteniendo intacto el `createdAt` original y actualizando el `updatedAt`.

### REQ-05: Audit Trail & Historical Record (List View)
**User Story:** Como Oficial de Cumplimiento, quiero ver un historial tabular de todas las evaluaciones previas generadas por el sistema, para poder auditar las decisiones automatizadas y exportar evidencias si un regulador lo solicita.

**Acceptance Criteria:**
1. **[Ubiquitous]** El sistema deberá proveer una vista secundaria (Dashboard/Historial) renderizada mediante Next.js Server Components, mostrando una tabla de datos (Data Table).
2. **[Event-driven]** **Cuando** el usuario navega a la vista de historial, el sistema deberá consultar la base de datos SQLite y listar los registros ordenados cronológicamente de forma descendente (los más recientes primero).
3. **[Ubiquitous]** La tabla deberá mostrar las siguientes columnas obligatorias: Fecha (formateada a zona horaria local), RUC (Enmascarado visualmente ej. `***-***-1234`), Nombre de Empresa, y el Risk Score con su respectivo color corporativo (Badge).
4. **[State-driven]** **Mientras** la base de datos no contenga ninguna evaluación de riesgo registrada, el sistema deberá mostrar un "Empty State" (estado vacío) amigable con el mensaje: "No hay evaluaciones registradas en el sistema."

### REQ-06: Headless Risk Evaluation API (System-to-System)
**User Story:** Como Arquitecto de Integración, quiero disponer de un endpoint RESTful seguro que exponga el motor de riesgo, para que otros sistemas internos (como el CRM corporativo) puedan solicitar evaluaciones automáticamente sin intervención humana.

**Acceptance Criteria:**
1. **[Ubiquitous]** El sistema deberá exponer un Next.js Route Handler (Endpoint REST) bajo la ruta `/api/v1/evaluate-risk` que acepte peticiones POST.
2. **[Event-driven]** **Cuando** el endpoint recibe un payload en formato JSON, el sistema deberá validarlo reutilizando **exactamente el mismo esquema Zod (`partnerSchema`)** que utiliza el frontend.
3. **[Event-driven]** **Cuando** la validación es exitosa, el sistema deberá invocar a la capa de servicio (`RiskAssessmentService`) y devolver una respuesta JSON estructurada con el `RiskScore`, el `Reason Code` y un HTTP Status `200 OK`.
4. **[Event-driven]** **Cuando** el payload entrante falla la validación de Zod, el sistema deberá devolver inmediatamente un JSON con los detalles estructurados de los campos inválidos y un HTTP Status `400 Bad Request`, sin tocar la base de datos.