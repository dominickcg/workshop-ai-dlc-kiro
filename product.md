---
inclusion: fileMatch
fileMatchPattern: ["src/**/*.ts", "src/**/*.tsx"]
---

# Aura: Product & Domain Standards
**Proyecto:** Aura Partner Validation Portal (MVP)
**Alcance:** Principios de producto, lenguaje ubicuo (DDD), estándares de formato de negocio y tono de comunicación.

## 1. Lenguaje Ubicuo (Ubiquitous Language)
Para evitar ambigüedades entre el código, la UI y el negocio, el agente debe usar estrictamente esta terminología en variables, bases de datos y textos visibles:
* **Partner (Socio):** Es la empresa o entidad que está siendo evaluada. Queda prohibido usar los términos `User`, `Client` o `Customer` para referirse a ellos.
* **Risk Assessment (Evaluación de Riesgo):** Es el proceso y el resultado de evaluar a un Partner. No usar `Check`, `Test` o `ValidationResult`.
* **Risk Score (Nivel de Riesgo):** El resultado categórico. Solo existen tres estados válidos a nivel de producto: `LOW` (Bajo Riesgo), `MEDIUM` (Riesgo Medio) y `HIGH` (Riesgo Alto).
* **Tax ID / RUC:** El identificador fiscal de la empresa. En la UI debe mostrarse localizado (ej. "RUC" para Perú), pero en el dominio interno siempre será `taxId`.

## 2. Estándares de Datos de Negocio
Las reglas sobre cómo el producto trata la información sensible y financiera:
* **Manejo de Moneda (Currency):** Todo valor monetario (ej. Facturación Anual) debe procesarse y almacenarse en la base de datos en su unidad menor (centavos/céntimos) usando números enteros para evitar errores de coma flotante. En la UI, debe formatearse con separadores de miles y el símbolo de la moneda local.
* **Zonas Horarias (Timezones):** Cualquier fecha de evaluación o auditoría debe almacenarse en formato ISO 8601 estándar en **UTC**. La conversión a la zona horaria del usuario (ej. Lima/Bogotá) solo debe ocurrir en la capa de presentación (Frontend).
* **Enmascaramiento (Data Masking):** Si el producto muestra identificadores fiscales o cuentas en pantallas de resumen, por defecto deben estar enmascarados (ej. `***-***-1234`), mostrando solo los últimos 4 dígitos.

## 3. Principios de Transparencia y Resolución
Cómo el producto interactúa con el usuario final cuando hay fricción:
* **Cero Cajas Negras:** Si un Partner es catalogado como `HIGH` (Riesgo Alto), el producto *siempre* debe generar y almacenar al menos un "Reason Code" (Código de Razón) legible por humanos. El producto no puede rechazar a nadie sin una justificación trazable.
* **Degradación Informativa:** Si un servicio de terceros necesario para validar el riesgo no está disponible, el producto no debe mostrar un mensaje genérico de "Error 500". Debe informar: *"La validación automática está temporalmente pausada. Su solicitud ha sido guardada en estado 'Pendiente de Revisión'."*

## 4. Tono y Voz de la Interfaz
* **Neutral y Profesional:** Al ser un producto B2B para sectores regulados (Banca, Construcción, Pharma), el texto de la interfaz debe ser directo, objetivo y sin jerga coloquial o emojis informales. 
* **Ejemplo Incorrecto:** "¡Ups! Parece que tu RUC está mal escrito 😅".
* **Ejemplo Correcto:** "El formato del documento de identidad fiscal ingresado no es válido. Verifique los datos."