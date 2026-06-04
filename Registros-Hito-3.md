# Planificación, Pruebas y Desarrollo - Hito 3

Este documento detalla la planificación, el diseño de la API REST, la estrategia de pruebas unitarias y los resultados del proceso de desarrollo e integración llevados a cabo para el **Hito 3**.

---

## 🛠️ 1. Planificación y Priorización (HU010)

Para esta iteración, se priorizó el desarrollo de la siguiente historia de usuario basada en las estimaciones previas de Planning Poker:

* **Historia de Usuario:** **HU010 - Seguimiento de Solicitud** (Puntuación: **3 Story Points**).
* **Justificación:** Permitir al usuario conocer en tiempo real el estado de su solicitud de crédito de consumo, asegurando transparencia en el proceso.
* **Responsable de Desarrollo:** Kran Olivares.
* **Resultado:** Implementada con éxito en el commit [0a8d172](https://github.com/SmokePythonCL/GRUPO9-2026-PROYINF/commit/0a8d1727aab96003c7ed3f50c443b4e8bf0dcc52) (~4 horas de desarrollo).

---

## ⚙️ 2. Refactorización y Diseño de la API REST

Como parte de las tareas iniciales, se realizó una limpieza del repositorio y una adecuación del backend:
* **Limpieza:** Se eliminó el archivo obsoleto `mock-api.js`.
* **Refactorización:** Se actualizó `index.js` para estructurar y formatear los endpoints de manera clara siguiendo el estándar REST.

### 📌 Endpoints Identificados
| Método | Endpoint | Historia de Usuario | Descripción / Comportamiento |
| :--- | :--- | :--- | :--- |
| **POST** | `/api/loans` (con `dryRun: true`) | HU001 (Simulación) | Permite calcular el valor de las cuotas sin persistir la información. |
| **POST** | `/api/loans` (sin `dryRun`) | HU005 (Creación) | Creación formal de una nueva solicitud de préstamo. |
| **GET** | `/api/loans` | HU007 (Historial) | Obtiene la lista de préstamos del usuario autenticado de forma cronológica. |
| **GET** | `/api/loans/:id` | HU007 (Detalle) | Visualización detallada de la información de una solicitud específica. |

---

## 🧪 3. Estrategia y Plan de Pruebas Unitarias

Para asegurar la robustez de la API REST, se implementó una estrategia sistemática de pruebas bajo la siguiente metodología:
1. **Nomenclatura de Ramas:** Creación de ramas independientes con el formato `tests/<tema>-<nombre>`.
2. **Casos de Prueba:** Definición de clases de equivalencia y valores frontera, documentados en `README_tests.md`.
3. **Implementación:** Desarrollo de scripts de prueba en Python usando el framework `unittest` y la librería `requests`.

---

## 📈 4. Distribución y Resultados de las Pruebas Unitarias

A continuación, se detallan las pruebas desarrolladas, sus responsables, tiempos de implementación y capturas de éxito.

### 📝 Resumen de Pruebas y Resultados

#### 🔹 Prueba 1: Simulación de Préstamo (POST `/api/loans` con `dryRun: true`)
* **Objetivo:** Validar que el cálculo de la cuota mensual y el monto total de la simulación sea correcto y coherente.
* **Responsable:** Matías Romo.
* **Esfuerzo:** ~8 horas de desarrollo.
* **Resultado:**
  ![Prueba 1](https://github.com/user-attachments/assets/1edb305c-421c-48ba-8878-ac08c5dcbf66)

#### 🔹 Prueba 2: Creación y Autorización (POST `/api/loans` sin `dryRun`)
* **Objetivo:** Validar la creación exitosa (código 201) con formato de ID `L-...` y restringir el acceso sin token (código 401).
* **Responsable:** Martina Madrid.
* **Esfuerzo:** ~5 horas de desarrollo.
* **Resultado:**
  ![Prueba 2](https://github.com/user-attachments/assets/6623e478-3f47-454b-83a8-f88d50da7327)

#### 🔹 Prueba 3: Historial de Préstamos (GET `/api/loans`)
* **Objetivo:** Validar que la lista obtenida contenga campos obligatorios (fecha, montos, estado) y respete el orden cronológico.
* **Responsable:** Alejandro Ortiz.
* **Esfuerzo:** ~7 horas de desarrollo.
* **Resultado:**
  ![Prueba 3](https://github.com/user-attachments/assets/9f8f9d91-1d56-4279-9d76-969aab258ce4)

#### 🔹 Prueba 4: Detalle de Préstamo (GET `/api/loans/:id`)
* **Objetivo:** Validar la visualización completa de los campos del préstamo, así como el manejo de errores (404) para IDs inexistentes o de otros usuarios.
* **Responsable:** Vicente Jiménez.
* **Esfuerzo:** ~9 horas de desarrollo (repartidas en dos días).
* **Resultado:**
  ![Prueba 4](https://github.com/user-attachments/assets/3e5e9b37-c2a5-45ca-a99b-1e44a81b8606)

---

## 🚀 5. Integración y Entrega (CI/CD)

Todas las pruebas unitarias y la HU010 fueron integradas de manera exitosa mediante Pull Requests a la rama `main`. Tras resolver un conflicto menor de dependencias en una de las ramas de prueba, el repositorio se encuentra estable y listo para la entrega.

* 🌐 **Tablero de Trabajo:** [Tablero Digital DCC](https://tablero-digital.dcc.uchile.cl/invite/board/141/11bc539c353a3e18)
* **Estado de la Entrega:** Todos los checks aprobados.
