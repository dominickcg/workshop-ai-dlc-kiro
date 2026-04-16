---
inclusion: fileMatch
fileMatchPattern: ["**/*.test.ts", "**/*.test.tsx", "**/tests/**/*"]
---

# Aura: Quality Assurance & Testing Standards
**Proyecto:** Aura Partner Validation Portal (MVP)
**Alcance:** Estrategia de pruebas unitarias, de integración y validación visual automatizada mediante Agente.

## 1. Pirámide de Pruebas y Cobertura
Para asegurar la fiabilidad en sectores críticos (Banca/Pharma), Aura sigue una jerarquía de pruebas estricta:
* **Unit Tests (Capa de Servicio):** El 100% de la lógica del `RiskAssessmentService` debe estar cubierta. No se permiten despliegues si el motor de scoring tiene fallos de lógica.
* **Integration Tests (Server Actions):** Pruebas que validen el flujo completo desde la recepción del dato (Zod) hasta la persistencia en SQLite.
* **E2E / UI Validation:** Pruebas de flujo de usuario (Onboarding de Partner) ejecutadas y validadas directamente en el navegador.

## 2. Validación Autónoma con Chrome DevTools MCP
Este es el estándar para la validación en tiempo real durante el desarrollo:
* **Inspección de Consola:** Kiro debe usar el MCP de Chrome para verificar que no existan `errors` ni `warnings` de React o de red al cargar el formulario de Aura.
* **Validación de DOM:** Tras generar un componente, el agente debe inspeccionar el árbol de elementos para asegurar que las etiquetas de accesibilidad (`aria-labels`) y los IDs de los campos coincidan con el contrato de integración.
* **Visual Check:** Kiro debe verificar que los estados de riesgo (`LOW`, `MEDIUM`, `HIGH`) se pinten con los colores corporativos definidos en `frontend-ui-rules.md` inspeccionando las clases de Tailwind aplicadas en el navegador.

## 3. Estándares de Unit Testing (Vitest/Jest)
* **Aislamiento Total:** Los tests unitarios deben usar *mocks* para la base de datos (Prisma). Nunca deben depender de una conexión real a SQLite para pasar.
* **Casos de Borde (Edge Cases):** Es obligatorio testear el comportamiento del motor de riesgo con datos nulos, RUCs inválidos y montos de facturación extremos (ej. $0 o $1,000,000,000).
* **Naming de Tests:** Los tests deben leerse como requerimientos de negocio: 
  `describe("Risk Engine", () => { it("should assign HIGH risk if sector is Construction and revenue > 1M") })`.

## 4. Definición de Hecho (Definition of Done - DoD)
Una funcionalidad de Aura no se considera terminada hasta que:
1.  El código pasa el Linter y el Type-check.
2.  Los tests unitarios y de integración son exitosos.
3.  **Validación de Chrome:** Kiro ha ejecutado la aplicación en el navegador mediante el MCP, ha llenado el formulario exitosamente y ha confirmado que la consola está limpia.

## 5. Reporte de Calidad
* **Trazabilidad de Fallos:** Si una prueba falla en el navegador, Kiro debe capturar el estado del DOM y los errores de la consola mediante el MCP para generar un reporte de corrección (Bug Report) antes de intentar arreglarlo.