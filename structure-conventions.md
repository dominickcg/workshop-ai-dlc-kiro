---
inclusion: fileMatch
fileMatchPattern: ["src/**/*"]
---

# Aura: Repository Structure & Naming Conventions
**Proyecto:** Aura Partner Validation Portal (MVP)
**Alcance:** Organización estricta de directorios, convenciones de nombres de archivos y separación de dominios dentro del repositorio.

## 1. Convenciones de Nomenclatura (Strict Naming)
Para garantizar la consistencia en todo el código base generado:
* **Directorios/Carpetas:** Usar estrictamente `kebab-case` (ej. `/partner-validation`, `/risk-engine`).
* **Componentes React:** Usar `PascalCase` con extensión `.tsx` (ej. `RiskScoreCard.tsx`, `PartnerForm.tsx`).
* **Archivos de Lógica (Servicios, Repositorios, Utilidades):** Usar `camelCase` con extensión `.ts` e incluir su sufijo de dominio (ej. `riskAssessmentService.ts`, `partnerRepository.ts`, `formatCurrency.ts`).
* **Esquemas y Tipos Compartidos:** Usar `camelCase` (ej. `partnerSchema.ts`).

## 2. Estructura Raíz del Proyecto
La raíz del proyecto debe mantenerse limpia. Solo se permiten archivos de configuración y carpetas de alto nivel:
* `/prisma/`: Contiene el `schema.prisma` y la carpeta de migraciones.
* `/docs/` o `/.kiro/`: Contiene estos documentos de Steering (`*.md`) y la documentación de arquitectura.
* `/public/`: Assets estáticos (imágenes, SVGs puros).
* `/src/`: **Todo** el código fuente de la aplicación debe vivir obligatoriamente dentro de esta carpeta.

## 3. Arquitectura del Directorio `/src`
Esta es la topología innegociable de la aplicación, separando claramente la vista de la lógica de negocio:

### 3.1. Capa de Presentación y Enrutamiento (`/src/app`)
Exclusivo para el App Router de Next.js. Prohibido colocar lógica de negocio aquí.
* `layout.tsx` / `page.tsx`: Estructura visual de las rutas.
* `loading.tsx`: **Obligatorio.** Debe contener los skeletons (esqueletos) de la UI para estados de carga.
* `error.tsx`: **Obligatorio.** Frontera de error para capturar caídas en Client Components de forma elegante.
* `/api/`: (Solo si es estrictamente necesario para webhooks externos. Preferir Server Actions).

### 3.2. Capa de Componentes Visuales (`/src/components`)
* `/ui/`: Componentes base reutilizables, "tontos" y agnósticos al dominio, generados por Shadcn UI (ej. `Button.tsx`, `Input.tsx`, `Toast.tsx`).
* `/features/`: Componentes acoplados al dominio de Aura. Deben agruparse por contexto (ej. `/features/partner/PartnerForm.tsx`, `/features/risk/RiskBadge.tsx`).

### 3.3. Capa de Lógica de Negocio (`/src/services`)
* Aquí reside el corazón de Aura. Archivos como `riskAssessmentService.ts` toman decisiones, aplican las reglas de compliance y calculan el score.
* **Regla estricta:** Esta capa no sabe que existe HTTP, React, ni Next.js. Solo recibe datos validados, procesa algoritmos y devuelve resultados.

### 3.4. Capa de Acceso a Datos (`/src/repositories`)
* Aquí reside la persistencia. Archivos como `partnerRepository.ts` encapsulan las llamadas a Prisma Client.
* **Regla estricta:** Solo ejecutan operaciones CRUD y transacciones de base de datos. No toman decisiones de negocio.

### 3.5. Capa Transversal: Contratos e Integración (`/src/lib`)
* `/validations/`: Aquí viven los esquemas de Zod compartidos entre Frontend y Backend (ej. `partnerSchema.ts`). Es la **Única Fuente de Verdad**.
* `/actions/`: Aquí viven los Next.js Server Actions (ej. `evaluatePartnerAction.ts`). Actúan como controladores: reciben la petición, validan con Zod en `/validations/`, y llaman a `/services/`.
* `/utils/`: Funciones puras de ayuda (ej. formateo de fechas, enmascaramiento de RUC).

## 4. Estándares de Testing & QA
Para garantizar la calidad en sectores regulados, Aura separa los tests por su alcance:

### 4.1. Unit Tests (Co-ubicación)
Los tests que validan una función o componente de forma aislada se colocan junto al código fuente para facilitar el mantenimiento.
* **Ejemplo:** `src/services/riskService.ts` ➡️ `src/services/riskService.test.ts`.

### 4.2. E2E & Visual Validation (`/tests/e2e`)
Pruebas de flujo completo que requieren el uso del **Chrome DevTools MCP**.
* **Propósito:** Validar que el portal de Aura cargue, el formulario se envíe y los colores de riesgo se pinten correctamente en el navegador.
* **Nomenclatura:** Basada en el proceso de negocio (ej. `partner-onboarding.test.ts`).

### 4.3. Integration Tests (`/tests/integration`)
Pruebas que validan la unión entre Server Actions y la base de datos SQLite.
* **Propósito:** Asegurar que el contrato definido en el Steering de Integración se respete de punta a punta.