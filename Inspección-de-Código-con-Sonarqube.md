**¿Qué es `SonarQube`?** Es una herramienta de análisis estático de software, por ende permite la "revisión automatizada del código fuente sin necesidad de ejecutarlo".

Los objetivos de esta inspección serán: Detectar defectos, vulnerabilidades y malas prácticas de forma temprana.

El plan será el siguiente:

<img width="669" height="200" alt="image" src="https://github.com/user-attachments/assets/8316ccf7-a75a-4cf9-8ac1-4b668514d77d" />

Puntos de pauta:

* Ejecución de inspección con Sonarqube, Ejecucuión correcta de una inspección de software para una sección relevante del producto, 10%

* Documentación y versionamiento de resultados de inspección, Documentación de resultados a través de screenshots de 2 quality issues, con su descripción y severidad, versionados en carpeta "inspections/", 8%

* Recomendaciones para la mejora de código, Recomendaciones hechas por la aplicación y cómo serán abordadas, 8%

Para esto utilizamos SonarCloud en nuestro repositorio **público**. La cual es una versión en la nube de la herramienta SonaQube y que también cuenta con un plan gratuito para repositorios en estado público.

**¿Qué es versionar?** Se refiere a una manera de registrar el trabajo realizado, consiste en guardar en el repositorio (en nuestro caso /inspections) archivos de captura y/o reporte y subirlos a traves de git(en realidad, un sistema de gestion de versiones) para que queden vinculados a un historial de cambios de código y avance auditable.


---


## **Ejecución de la inspección**

Se configuró el proyecto en SonarCloud para realizar el análisis estático automatizado.

<img width="1535" height="754" alt="image" src="https://github.com/user-attachments/assets/5a8b2fc8-e0ed-4177-a65f-95fe9887d16b" />


**Responsable:** Kran

**Tiempo empleado:** 1 minuto

## **Evidencia de inspección**

Se identificaron diversos _code smells_ y _vulnerabilidades_. Como evidencia, adjuntamos capturas de pantalla de los dos _quality issues_ seleccionados para corrección:

1. Refactorización de funciones anidadas: [Quality Issue 1](https://github.com/SmokePythonCL/GRUPO9-2026-PROYINF/blob/main/Proyecto/inspections/Quality%20Issue%201.png)


2. Asociación de etiquetas a controles: [Quality Issue 2](https://github.com/SmokePythonCL/GRUPO9-2026-PROYINF/blob/main/Proyecto/inspections/Quality%20Issue%202.png)

**Plan de mejora**

Se definió el siguiente plan basado en la severidad reportada:

- Refactorizar `beneficios/page.js` para reducir la profundidad de anidamiento.

- Asociar etiquetas `label` con sus respectivos `input` en `ajustes/page.jsx` para mejorar accesibilidad y fiabilidad.

**Versionamiento de inspección inicial**

Evidencias almacenadas en el repositorio bajo el commit [312c6c0](https://github.com/SmokePythonCL/GRUPO9-2026-PROYINF/commit/312c6c0f623b1b15ec1bcf470bb4b4d2fb58ad6f)

**Responsable:** Kran y Vicente

**Tiempo empleado:** 30 min

## **Recomendaciones para la mejora de código**


Tras el análisis estático, la plataforma destaca áreas clave para fortalecer la fiabilidad y mantenibilidad del sistema a largo plazo. Abordar estas recomendaciones es fundamental para evitar la degradación del código y asegurar que la plataforma sea escalable y fácil de mantener para futuros integrantes del equipo.

**Hallazgos y Acciones Propuestas:**

- **Accesibilidad y Fiabilidad:** Se detectó la necesidad recurrente de asociar etiquetas `label` con sus respectivos controles `input` en los formularios. Esto no solo mejora la accesibilidad, sino que asegura que la interfaz cumpla con los estándares web necesarios para una fiabilidad de datos robusta.

- **Mantenibilidad de Código:** SonarCloud sugiere optimizar la estructura de las funciones (evitando el anidamiento excesivo) y utilizar formas modernas de referencia a variables globales.

    - Acción específica: Preferir el uso de `globalThis.window` sobre `window` para asegurar una referencia más segura y consistente en diferentes entornos.

- **Gestión de Deuda Técnica:** La corrección de estos _Code Smells_ es vital para reducir la carga cognitiva al leer el código, facilitando futuras modificaciones sin el riesgo de introducir _bugs_ accidentales.


**Responsable:** Kran

**Tiempo empleado:** 10 min