# Planificación y Diseño Arquitectónico - Hito 2

Este documento presenta la planificación del proyecto, el marco metodológico de estimación, las decisiones de arquitectura del software y los diagramas clave definidos para abordar los desafíos del **Hito 2**.

---

## 🛠️ 1. Planificación y Estimación de Historias de Usuario

Para la gestión del backlog y la estimación de esfuerzo de las historias de usuario (HU7 a HU11 en los *issues* del repositorio) correspondientes al Hito 2, se implementó un proceso estructurado de estimación.

### 🃏 Metodología: Planning Poker
Las historias de usuario definitivas se estimaron de manera colaborativa utilizando la plataforma [Firepoker.app](https://firepoker.app/), aplicando una escala secuencial para determinar los *Story Points*.

> [!NOTE]
> **Resultados de la Estimación en Firepoker:**
> ![Resultados Planning Poker](https://github.com/user-attachments/assets/5611ecfd-6102-46af-b686-6057c9497a12)

### 📏 Escalas de Medición Utilizadas
Se definieron dos herramientas clave para estandarizar la asignación de puntos basados en complejidad y esfuerzo:

| Escala de Story Points | Escala de Complejidad y Esfuerzo |
| :---: | :---: |
| ![Escala de Story Points](https://github.com/user-attachments/assets/0ddda009-45da-4ed4-9d17-dc2d1589dd21) | ![Detalle Escala](https://github.com/user-attachments/assets/b5fd140b-8321-48d1-bb7a-cfe71a8562e0) |

---

## 📐 2. Modelo de Dominio y Contexto

### 🏛️ Justificación del Modelo de Dominio
Se decidió mantener el **Modelo de Dominio** conceptual sin alterarlo para la implementación de software. Dado que este modelo representa las reglas y conceptos de negocio puros (la operación de préstamo de crédito de consumo de punta a punta) y no componentes tecnológicos, actúa como una base fundamental de entendimiento común para el equipo y el cliente.

### 🗺️ Diagrama de Contexto
El diagrama de contexto se actualizó para reflejar la relación del sistema con los actores relevantes.
* 🔗 **Ver detalles actualizados:** [Actores Relevantes y Diagrama de Contexto](Actores-Relevantes-y-Diagrama-de-Contexto)

---

## ⚙️ 3. Diagramas de Secuencia y Procesos Requeridos

Con el fin de abordar los requerimientos complejos del semestre, se diseñaron diagramas de secuencia específicos para dos flujos clave:

1. **Lectura de Documentos OCR:** Flujo de captura y procesamiento automático de datos desde documentos cargados por el usuario.
2. **Motor de Montos Óptimos:** Simulación y sugerencias personalizadas de montos óptimos de crédito.

* 🔗 **Ver diagramas e integraciones:** [Diagramas de Secuencia](Diagramas-de-secuencia)

---

## 📋 4. Seguimiento del Proyecto y Estado de Avance

Para asegurar la integración de las historias de usuario prioritarias del hito, se realiza el seguimiento a través del tablero digital del proyecto.

* 🌐 **Tablero de Trabajo:** [Tablero Digital DCC](https://tablero-digital.dcc.uchile.cl/invite/board/141/11bc539c353a3e18)

![Estado de Integración](https://github.com/user-attachments/assets/0e908a5d-93a8-47ef-8a57-55afb51c5974)

---

### 🎨 Material Adicional
* **Presentación del Proyecto:**
  
  ![Diapositiva de Presentación](https://github.com/user-attachments/assets/08f70a0a-54ad-4d8a-97f3-e518fd55ef70)
