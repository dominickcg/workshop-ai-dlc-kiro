---
inclusion: fileMatch
fileMatchPattern: ["src/**/*.ts", "src/**/*.tsx"]
---

# Aura Portal: Frontend & UI/UX Standards
**Proyecto:** Aura Partner Validation Portal (MVP)
**Alcance:** Reglas específicas para el desarrollo del cliente web y la interfaz de usuario.

## 1. Tech Stack (Estricto)
El agente debe utilizar única y exclusivamente las siguientes tecnologías para el desarrollo del frontend:
* **Framework Core:** Next.js 15 (App Router).
* **Lenguaje:** TypeScript (Strict Mode obligatorio).
* **Estilos:** Tailwind CSS v3+.
* **Componentes UI:** Shadcn UI (Radix Primitives bajo el capó).
* **Iconografía:** Lucide React.
* **Manejo de Formularios:** React Hook Form + Zod (para validación de esquemas).

*Nota Crítica: Queda prohibido el uso de librerías de componentes externas como Material UI, Bootstrap, o styled-components. Todo el CSS debe ser utility-first con Tailwind.*

## 2. UI/UX Design System (Aura Corporate Theme)
El diseño debe transmitir seguridad, confianza y modernidad (B2B Corporativo).

* **Paleta de Colores:**
    * Fondo Principal: Slate 950 (`bg-slate-950`) - Dark Mode por defecto.
    * Fondo Secundario/Tarjetas: Slate 900 (`bg-slate-900`).
    * Acento Principal (Brand): Blue 600 (`text-blue-600`, `bg-blue-600`) para botones primarios y links.
    * Estados: Red 500 (Riesgo Alto/Error), Yellow 500 (Riesgo Medio/Warning), Emerald 500 (Riesgo Bajo/Success).
* **Tipografía:** Inter (fuente sans-serif limpia). Usar jerarquía clara:
    * Títulos: `text-2xl font-bold tracking-tight text-slate-50`.
    * Cuerpo/Formularios: `text-sm text-slate-300`.
* **Layout & Espaciado:**
    * Uso estricto de los espaciados de Tailwind (`p-4`, `m-6`, `gap-4`).
    * Las tarjetas de formularios deben tener bordes sutiles (`border border-slate-800`) y esquinas redondeadas (`rounded-xl`).
    * El diseño debe ser completamente *Mobile-First* y responsivo (usar prefijos `md:`, `lg:`).
* **Sistema de Notificaciones (Toasts):** Para el feedback no bloqueante (ej. "Borrador guardado automáticamente" o errores de red menores), utilizar la librería `sonner` o componentes Toast de Shadcn. Las alertas tipo `window.alert()` están estrictamente prohibidas.
* **Micro-interacciones:** Los botones de "Evaluar Riesgo" deben incluir un indicador visual (spinner o animación en el ícono) mientras la promesa del Server Action esté pendiente (`useTransition` o `useFormStatus`).

## 3. Comportamiento de Formularios y Validación
* **Feedback Inmediato:** Todos los campos del formulario deben mostrar errores de validación en tiempo real (mientras el usuario escribe), gestionados por Zod.
* **Estados de Carga:** Cualquier acción asíncrona (ej. enviar el RUC para evaluación) debe deshabilitar el botón de envío y mostrar un estado de carga claro (spinner o texto "Evaluando...").
* **Prevención de Errores:** Evitar que el usuario envíe datos con formatos incorrectos (ej. RUC debe aceptar solo números y longitud exacta).
* **Input Masking (Enmascaramiento):** Los campos numéricos críticos, como el RUC o la Facturación Anual, deben formatearse visualmente en tiempo real mientras el usuario escribe (ej. formatear automáticamente `1000000` a `1,000,000`).
* **Debounce en Entradas:** Si se implementa validación asíncrona (ej. verificar si el RUC ya existe en la base de datos antes de enviar el formulario), se debe aplicar un `debounce` de al menos 500ms para no saturar el servidor con peticiones en cada pulsación de tecla.

## 4. Accesibilidad (a11y)
* Todo componente interactivo debe ser navegable por teclado.
* Los contrastes de color deben cumplir con la normativa WCAG AA (asegurado por la paleta Slate/Blue).
* Los formularios deben tener etiquetas (labels) vinculadas correctamente a sus inputs (`htmlFor`).

## 5. Estructura de Componentes
* **Componentes Modulares:** Extraer partes reutilizables de la UI (ej. botones de estado, tarjetas de métricas) en pequeños componentes funcionales dentro de `/components/ui`.
* **Separación Lógica/Vista:** Los Client Components (`"use client"`) deben mantenerse al mínimo necesario (solo donde haya interactividad). Priorizar React Server Components (RSC) para pintar la UI estática.

## 6. Data Fetching & Server Interaction
* **Server Actions por Defecto:** Para el envío del formulario de validación de riesgo, utilizar exclusivamente **Next.js Server Actions**. Queda prohibido crear endpoints de API (`/api/...`) solo para procesar este formulario si no es estrictamente necesario para consumo externo.
* **Mutaciones Seguras:** El Server Action debe devolver un objeto tipado con el estado de la operación (ej. `{ success: boolean, data?: RiskResult, error?: string }`).
* **Revalidación:** Una vez guardado el prospecto, usar `revalidatePath` para actualizar cualquier tabla o dashboard de la interfaz sin necesidad de recargar la página.

## 7. Enrutamiento y Manejo de Errores
* **Manejo de Estados de Next.js:** El directorio `app/` debe implementar obligatoriamente los archivos `loading.tsx` (con un esqueleto/skeleton de la UI) y `error.tsx` (para capturar caídas de los Client Components).
* **Fronteras de Error (Error Boundaries):** Si el motor de riesgo del backend falla por un timeout o caída de base de datos, la UI no debe romperse ("White screen of death"). Debe mostrar un componente de fallback amigable indicando: "El servicio de evaluación no está disponible en este momento".