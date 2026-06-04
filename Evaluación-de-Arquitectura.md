# Descripción de la Arquitectura

La arquitectura de nuestro sistema sigue un patrón de tres capas: 

(1) Frontend en Next.js/React con Tailwind CSS, 

(2) Backend monolítico en Express.js con gestión de rutas centralizadas, y 

(3) Base de datos PostgreSQL containerizada. La comunicación es mediante API REST con autenticación JWT. 

Todo se orquesta con Docker Compose. 

El flujo principal es: usuario interactúa en frontend → solicitud HTTP → procesamiento en Express → consulta a BD → respuesta JSON."


# Concerns Identificados

## 1. Modifiability - Reducción del Acoplamiento

### ¿Qué es?
La arquitectura actual presenta un alto acoplamiento entre capas y componentes. Todo el código backend está centralizado en un único archivo (`index.js`) que mezcla rutas HTTP, lógica de autenticación, validaciones, operaciones de base de datos y reglas de negocio. El frontend tiene componentes que llaman directamente a la API sin una capa de abstracción consistente.

### ¿Por qué es importante?
Según el estudio ATAM de 15 años (Bellomo et al., 2015), Modifiability es el atributo de calidad más importante con 26% de ocurrencia en estudios de arquitectura. En específico, "reducir acoplamiento" es la preocupación #1 (32% de escenarios de modificabilidad). En nuestro contexto, cambios en reglas de negocio de préstamos, agregar nuevos tipos de préstamo o modificar flujos de aprobación impactan múltiples capas simultáneamente.

### ¿Cómo impacta decisiones arquitectónicas?

Determina si se puede agregar nuevas funcionalidades sin modificar código existente (Principio Open/Closed)

Define la capacidad de reuso de componentes

Afecta el costo de mantenimiento a largo plazo

Influye en cómo se organizan las responsabilidades entre frontend y backend


## 2.  Performance - Latency (Mantener tiempos de respuesta bajo carga)

### ¿Qué es?
El sistema actual no posee optimizaciones para garantizar bajos tiempos de latencia bajo carga concurrente. Las consultas a base de datos no tienen índices optimizados, no hay estrategia de caching, el frontend carga datos sin compresión y no hay limitación de payload en respuestas.

### ¿Por qué es importante?
Según ATAM Study 2, Performance es la 2da-3ra preocupación más importante (16% de ocurrencia). En particular, "mantener latencia en respuestas de capacidades críticas" es relevante. En un sistema de préstamos, el simulador de cuotas y búsquedas de solicitudes son consultas frecuentes que afectan la experiencia del usuario.

### ¿Cómo impacta decisiones arquitectónicas?

Define qué datos deben cachearse y por cuánto tiempo

Afecta la estructura de índices en la base de datos

Determina si se necesita una capa de caché distribuido (Redis)

Influye en la estrategia de paginación y lazy loading en frontend


## 3. Deployability - Reducir complejidad de despliegue y ciclo de testing

### ¿Qué es?
Aunque el sistema usa Docker, la estrategia de despliegue es frágil. El esquema de base de datos se crea dinámicamente con DROP TABLE (destructivo), no hay versionado de migraciones, no existe CI/CD definido, y los cambios de BD pueden ser incompatibles con versiones anteriores.

### ¿Por qué es importante?
Deployability es un concern emergente en IT projects desde 2013 (10% de ocurrencia en ATAM Study 2). El objetivo es "minimizar ciclo de despliegue y testing" y "reducir complejidad de configuración de instalación". Un sistema frágil en despliegue genera deuda técnica y riesgo de downtime.

### ¿Cómo impacta decisiones arquitectónicas?

Define si el despliegue es manual o automatizado
Afecta la posibilidad de rollback seguro ante fallos
Determina cómo se manejan cambios de esquema sin perder datos
Influye en la compatibilidad entre versiones de API y BD