---
inclusion: always
---

# Aura: Global Engineering Standards
**Alcance:** Reglas transversales obligatorias para todos los repositorios y agentes (IA/Humanos) operando en el ecosistema de Aura.

## 1. Arquitectura y Diseño del Sistema
- **Separación de Responsabilidades (Separation of Concerns):** Aísla estrictamente la lógica de dominio (Core de Negocio) de las interfaces de usuario, protocolos de red (HTTP/gRPC) y persistencia de datos.
- **Inversión de Dependencias:** Los módulos de alto nivel (reglas de negocio) no deben depender de los de bajo nivel (bases de datos, APIs externas). Ambos deben depender de abstracciones.
- **Agnosticismo de Infraestructura:** Diseña el sistema asumiendo que el mecanismo de almacenamiento o el proveedor en la nube pueden cambiar en cualquier momento.

## 2. Calidad de Código (Clean Code)
- **KISS (Keep It Simple, Stupid) & YAGNI (You Aren't Gonna Need It):** Prioriza la simplicidad brutal. No implementes abstracciones ni funcionalidades anticipando un futuro que aún no existe.
- **Lenguaje Ubicuo:** Utiliza estrictamente la terminología del negocio para nombrar clases, métodos y variables (ej. usa `RiskAssessment` o `PartnerKYC`, prohibido usar términos genéricos como `DataProcessor` o `Manager`).
- **Inmutabilidad por Defecto:** Evita mutar el estado de los objetos y variables. Prioriza estructuras de datos inmutables y funciones puras para prevenir efectos secundarios impredecibles.
- **Regla del Boy Scout:** Si tocas un archivo y ves deuda técnica menor o falta de formato, arréglalo antes de hacer el commit.

## 3. Seguridad y Cumplimiento (Compliance-First)
- **Zero Trust & Zero Secrets:** Queda estrictamente prohibido hardcodear credenciales, tokens, llaves criptográficas o URLs de entornos privados en el código fuente.
- **Protección de PII y Datos Sensibles:** La Información Personal Identificable (PII) o datos financieros (PCI) *nunca* deben ser registrados en consola, logs de aplicación o herramientas de monitoreo.
- **Validación Fronteriza:** Toda entrada de datos proveniente del exterior (usuarios, APIs de terceros, bases de datos no confiables) debe ser validada y sanitizada en el límite del sistema antes de entrar a la lógica de dominio.

## 4. Manejo de Errores y Resiliencia
- **Errores Estructurados y Seguros:** Los errores devueltos a los clientes deben ser genéricos y estructurados (ej. códigos de error estándar). *Jamás* expongas stack traces o detalles de la infraestructura interna al exterior.
- **Fail Gracefully (Degradación Elegante):** Si una dependencia externa o servicio de terceros cae, el sistema debe manejar el fallo sin colapsar, devolviendo un estado predeterminado seguro o un error controlado.
- **Trazabilidad:** Todos los eventos críticos de negocio (ej. cambio de estado de un Partner) deben generar un rastro auditable con un identificador único de correlación.

## 5. Pruebas y Verificación (Testability)
- **Testability-First:** El código debe ser escrito pensando en cómo será probado. Si una función es difícil de probar en un entorno aislado, su diseño arquitectónico es incorrecto y debe ser refactorizado.
- **Cobertura de Lógica Crítica:** El 100% de los algoritmos de toma de decisiones (ej. motores de riesgo, cálculos financieros) deben estar cubiertos por pruebas unitarias deterministas independientes de cualquier framework.