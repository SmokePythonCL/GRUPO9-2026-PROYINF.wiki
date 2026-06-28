# Evaluacion de Arquitectura (ATAM)

## 1. Descripcion General de la Arquitectura

La arquitectura de nuestro sistema sigue un patrón de tres capas:

(1) Frontend en Next.js/React con Tailwind CSS, 

(2) Backend monolítico en Express.js con gestión de rutas centralizadas, y 

(3) Base de datos PostgreSQL containerizada. La comunicación es mediante API REST con autenticación JWT. Todo se orquesta con Docker Compose. 

Flujo principal: Usuario interactúa en frontend -> Solicitud HTTP -> Procesamiento en Express -> Consulta a BD -> Respuesta JSON.

---

## 2. Concerns y Analisis de Diseno

### Concern #1: Agilidad en la Evolución del Negocio (Modifiability)

**¿Qué es?** Actualmente, nuestro ciclo de entrega de nuevas funcionalidades de negocio está limitado por la estructura interna del backend. Al tener toda la lógica centralizada en un único archivo (index.js), cualquier requerimiento nuevo de los stakeholders se vuelve una operación de alto riesgo, ya que un cambio simple puede afectar servicios críticos del sistema.

**¿Por qué es importante?** Para los stakeholders, la capacidad de responder rápidamente a las demandas del mercado es un factor competitivo clave. El alto grado de interdependencia en nuestro código actual aumenta significativamente el Time-to-Market (tiempo de salida al mercado), lo que impide que podamos lanzar nuevas promociones de préstamos o ajustes financieros con la frecuencia que el negocio exige.

**¿Cómo impacta esto al negocio?**

- Costos de desarrollo: Cada nueva mejora requiere una inversión excesiva en pruebas de regresión, debido al alto riesgo de introducir errores involuntarios.

- Capacidad de respuesta: La dificultad para modificar el sistema actual limita nuestra agilidad para adaptarnos a cambios regulatorios o nuevas oportunidades de negocio.

- Riesgo de escalabilidad: El mantenimiento de un sistema altamente acoplado aumenta los costos operativos a medida que el proyecto crece.




| Fortalezas (Perspectiva de Negocio) | Debilidades (Perspectiva de Negocio)|
| :--- | :--- |
|- Existe una separación física clara entre Frontend y Backend, permitiendo despliegues independientes.<br>- El uso de API REST facilita la integración con futuras plataformas o aplicaciones móviles. | - El tiempo de implementación de nuevas funcionalidades supera las estimaciones iniciales debido a la deuda técnica.<br> - El riesgo de detener la operación del negocio ante cambios menores es alto, generando una sensación de fragilidad en el sistema.


**Propuesta de mejora para el negocio:**

Implementar una Arquitectura en Capas que permita aislar la lógica de negocio de los detalles técnicos. Esto nos permitirá:

- Acelerar el ciclo de desarrollo al trabajar sobre componentes independientes (ej. el módulo de préstamos no dependerá del módulo de usuarios).

- Reducir el costo de mantenimiento a largo plazo, facilitando que el equipo pueda escalar en paralelo sin bloqueos.


**Cambios necesarios para mejorar:**
Estructurar el backend en capas para aislar responsabilidades.

    /backend
      /routes        (Express routes. Ej: app.post('/api/loans', createLoan))
      /services      (Lógica de negocio. Ej: calculateMonthlyPayment())
      /models        (Acceso a BD. Ej: getLoanById())
      /middleware    (Auth, validación)
      /utils         (Funciones auxiliares)

---

### Concern #2: Optimización de la Experiencia de Usuario y Retención (Performance)

**¿Qué es?** Actualmente, nuestro sistema no cuenta con optimizaciones de carga para manejar múltiples usuarios simultáneos, lo que genera tiempos de respuesta elevados durante las operaciones críticas, como el simulador de cuotas y la búsqueda de solicitudes.

**¿Por qué es importante?** La velocidad del sistema es un diferenciador directo de la satisfacción del usuario. Según la evidencia, existe una correlación directa entre tiempos de espera prolongados y la tasa de abandono de los usuarios antes de completar una solicitud. Para nuestro negocio, cada segundo de latencia extra se traduce en una pérdida potencial de clientes que prefieren abandonar el proceso ante la falta de fluidez.

**¿Cómo impacta esto al negocio?**

- Retención de usuarios: Una interfaz rápida es fundamental para mantener al usuario dentro del flujo de préstamo hasta la conversión.

- Eficiencia operativa: Consultas lentas aumentan el consumo de recursos de nuestros servidores, lo que incrementa los costos operativos innecesariamente.

- Percepción de marca: La lentitud del sistema transmite una imagen de falta de profesionalismo y desconfianza, algo crítico en el manejo de productos financieros.


|Fortalezas (Perspectiva de Negocio) | Debilidades (Perspectiva de Negocio)|
|:--- | :---|
|- Tecnologías modernas (Next.js/Express) que tienen un alto potencial de optimización y respuesta rápida. | - La falta de optimización actual (caché, índices) genera una experiencia inconsistente que motiva el abandono del usuario.|

**Propuesta de mejora para el negocio:**

Implementar optimizaciones de rendimiento enfocadas en reducir drásticamente la latencia percibida por el usuario:

- Reducción de tiempos de espera: Mediante técnicas de caching y optimización de base de datos, garantizando que el simulador responda instantáneamente.

- Optimización de recursos: Implementar compresión de respuestas para que la aplicación funcione de manera ágil incluso en conexiones a Internet limitadas.


**Cambios necesarios para mejorar:**

    -- 1. Base de Datos: Agregar indices criticos
    CREATE INDEX idx_users_rut ON users(rut);
    CREATE INDEX idx_users_email ON users(email);
    CREATE INDEX idx_loans_user_rut ON loans(user_rut);

    // 2. Backend: Habilitar compresion y cache
    const compression = require('compression');
    app.use(compression());

    const NodeCache = require('node-cache');
    const cache = new NodeCache({ stdTTL: 3600 }); // 1 hora

    app.post('/api/loans/simulate', (req, res) => {
      const cacheKey = `sim_${req.body.amount}_${req.body.term}`;
      const cached = cache.get(cacheKey);
      if (cached) return res.json(cached);
      
      const result = calculateLoan(req.body);
      cache.set(cacheKey, result);
      res.json(result);
    });

---

### Concern #3: Continuidad Operativa y Gestión de Riesgos (Deployability)

**¿Qué es?** Actualmente, nuestro proceso de actualizaciones de software es frágil y conlleva un riesgo elevado de interrupción del servicio o pérdida de datos. La metodología de despliegue actual no garantiza la integridad de la información ni ofrece mecanismos automáticos de recuperación ante fallos.

**¿Por qué es importante?** La interrupción del servicio, por breve que sea, genera costos operativos directos y afecta la confianza del cliente. Para el negocio, es inaceptable que una actualización programada resulte en la pérdida de datos financieros o en periodos de inactividad (downtime) que impidan a los usuarios realizar sus trámites.

**¿Cómo impacta esto al negocio?**

- Mitigación de Riesgos: La falta de mecanismos de rollback (regreso a versiones anteriores) nos deja vulnerables ante despliegues fallidos.

- Eficiencia en el Ciclo de Vida: La dependencia de procesos de despliegue manuales o poco fiables aumenta el costo por cada nueva funcionalidad lanzada.

- Seguridad de la Información: La ausencia de migraciones controladas de base de datos pone en riesgo la persistencia de los registros financieros de nuestros usuarios.

|Fortalezas (Perspectiva de Negocio) | Debilidades (Perspectiva de Negocio)|
|:--- | :---|
|- El uso de Docker estandariza el entorno de ejecución, reduciendo problemas de "funciona en mi máquina". | - El proceso actual de actualización es destructivo, lo que impide asegurar la continuidad del negocio y la integridad de los datos.|

**Propuesta de mejora para el negocio:**

Establecer un ciclo de Despliegue Continuo (CI/CD) y migración de datos controlada para garantizar:

- Disponibilidad 24/7: Asegurar que las actualizaciones del sistema no interrumpan la experiencia de usuario.

- Integridad de Datos: Garantizar que los cambios en la estructura de base de datos sean reversibles y seguros, eliminando el riesgo de pérdida de información histórica.

- Calidad Garantizada: Automatizar las pruebas para asegurar que cada nueva funcionalidad cumpla con los estándares exigidos antes de llegar a producción.

**Cambios necesarios para mejorar:**

    // 1. Backend: Usar Knex.js para migraciones versionadas
    exports.up = (knex) => {
      return knex.schema.createTable('users', table => {
        table.text('rut').primary();
        table.text('email').notNullable().unique();
        table.timestamps(true, true);
      });
    };

    exports.down = (knex) => { return knex.schema.dropTable('users'); };

    # 2. Pipeline: .github/workflows/deploy.yml
    name: Deploy
    on: [push]
    jobs:
      test:
        runs-on: ubuntu-latest
        steps:
          - uses: actions/checkout@v2
          - name: Run tests
            run: npm test
          - name: Build and Push Docker image
            run: |
              docker build -t myapp:${{ github.sha }} .
              docker push myapp:${{ github.sha }}

---

### Concern #4: Security - Proteccion de Datos y Credenciales

**¿Qué es?** El sistema maneja datos financieros e identidad de usuarios, pero presenta vulnerabilidades en su configuración actual: gestión insegura del `JWT_SECRET` (dependencia frágil del `process.env` sin rotación), almacenamiento de `password_hash` que requiere revisión de algoritmos (bcrypt/argon2), y posible exposición estática del directorio de archivos (`uploads`).

**¿Por qué es importante?** En aplicaciones financieras, la confidencialidad y la integridad de los datos son críticas. Una brecha en el manejo del secreto JWT o la exposición de documentos subidos (rut, comprobantes) puede resultar en robo de identidad, pérdida de confianza y consecuencias legales.

| Fortalezas | Debilidades |
| :--- | :--- |
| - Uso de JWT para proteger sesiones state-less.<br>- Middleware bloquea acceso no autenticado.<br>- Hasheo de contraseñas implementado. | - Secretos mal gestionados o hardcodeados.<br>- Directorio de uploads potencialmente público.<br>- Falta de rate-limiting (protección contra fuerza bruta). |

**Cambios necesarios para mejorar:**
Validar que `JWT_SECRET` tenga suficiente entropía, ocultar la carpeta de uploads detrás de un endpoint autenticado (o usar AWS S3), e implementar un limitador de peticiones (`express-rate-limit`) en el endpoint de login.

## 3. Trade-offs y Riesgos Arquitectonicos

|Atributo | Trade-off (Beneficio vs. Costo) | Riesgo Asociado | Mitigación|
|:--- | :--- | :--- | :---|
|Modifiability | Invertir tiempo en refactorización inicial reduce drásticamente el costo y tiempo de futuros lanzamientos de producto. | La refactorización podría causar interrupciones temporales en el desarrollo de nuevas funciones si no se gestiona de forma incremental. | Realizar refactorización incremental (patrón strangler), implementando pruebas unitarias para asegurar estabilidad.
Performance | Mejorar tiempos de respuesta aumenta la retención y conversión de usuarios, aunque requiere un esfuerzo adicional de mantenimiento en el caché. | Un caché mal configurado podría mostrar datos obsoletos al usuario, afectando la confiabilidad financiera de los resultados. | Implementar tiempos de vida (TTL) claros y métricas de monitoreo para asegurar que la información presentada esté siempre actualizada.
Deployability | Automatizar despliegues (CI/CD) garantiza estabilidad y disponibilidad 24/7, a costa de una mayor complejidad de configuración inicial. | Cualquier error en el proceso de automatización podría detener el servicio si no cuenta con pruebas adecuadas en un entorno de staging. | Sustituir migraciones destructivas por procesos versionados y automatizar pruebas en el pipeline antes de cualquier despliegue.
Security | Implementar medidas de seguridad robustas protege la reputación de la empresa y asegura el cumplimiento legal, a costa de una configuración técnica más rigurosa. | Medidas de seguridad mal ajustadas (ej. rate-limiting estricto) podrían degradar la experiencia de usuarios legítimos. | Configurar umbrales de seguridad progresivos y realizar auditorías de acceso, asegurando el balance entre protección y usabilidad.|

## 4. Conclusión y Recomendaciones Priorizadas

La arquitectura actual ha cumplido exitosamente con los objetivos iniciales de lanzamiento rápido (Time-to-Market), logrando una separación funcional adecuada entre el Frontend y el Backend. Sin embargo, para soportar el crecimiento comercial de forma segura, es imperativo abordar la deuda técnica acumulada. El alto acoplamiento en la lógica del servidor y la falta de procesos de despliegue automatizados representan hoy un riesgo inaceptable para la continuidad operativa, la retención de clientes y la agilidad para lanzar nuevos productos financieros.

El diseño actual priorizó la velocidad inicial, pero requiere una evolución inmediata para garantizar operaciones continuas, seguras y competitivas en el mercado.

Para mitigar los riesgos de negocio más críticos detectados en esta evaluación ATAM, sin detener la entrega de valor al cliente, se proponen las siguientes 3 acciones estratégicas de ejecución inmediata:

- **Continuidad de Negocio y Protección de Datos (Deployability - Riesgo Crítico):** Reemplazar inmediatamente las operaciones destructivas de base de datos (DROP TABLE) por un sistema de migraciones versionadas (ej. Knex.js) y configurar respaldos automatizados. Esto elimina el riesgo de perder información financiera de los usuarios durante las actualizaciones y sienta las bases para despliegues sin interrupción de servicio (Zero Downtime).

- **Optimización de Conversión y UX (Performance - Quick Win):** Ejecutar scripts SQL para crear índices en las columnas de mayor consulta (rut, email, user_rut). Es una intervención de muy bajo costo técnico que reduce instantáneamente la latencia percibida por el cliente, previniendo el abandono de la plataforma durante procesos críticos como la simulación de préstamos.

- **Agilidad para Nuevos Productos (Modifiability - Desbloqueo Estratégico):** Evitar una reescritura masiva del sistema. En su lugar, iniciar una refactorización incremental aislando únicamente el dominio comercial más complejo (préstamos) hacia un nuevo componente (LoanService.js). Esto reducirá drásticamente el riesgo de fallos y acelerará el Time-to-Market para futuras funcionalidades solicitadas por los stakeholders, estableciendo un patrón replicable para el resto del equipo.