Ya realizada la inspección inicial, se procede a corregir codigo fuente con qulity issues. 

Para este apartado, continuamos con los ultimos pasos de un correcto análisis estático de software:
<img width="672" height="130" alt="image" src="https://github.com/user-attachments/assets/7128a717-cd3b-4e7c-b17e-8de50fd1548f" />






Puntos de Pauta

* Corrección de los 2 quality Issues del código seleccionado e identificados en la inspección, e incorporación a la plataforma 12%

* Resultados de re-inspección del código resultante, versionados en carpeta inspections 8%

---


### **Correción de quality issues**

Se procedió a la refactorización siguiendo las recomendaciones:

1. `beneficios/page.js` (Mantenibilidad)

- **Problema:** Funciones anidadas con más de 4 niveles de profundidad.

- **Solución:** Se extrajo la lógica de `loadScript` fuera de la función principal para reducir la complejidad ciclomática.

- **Commit:** [2f20679](https://github.com/SmokePythonCL/GRUPO9-2026-PROYINF/commit/2f20679434d948af30f99f77e5e53a13e84a9b54).

2. `ajustes/page.jsx` (Fiabilidad)

- **Problema:** Formulario `label` sin asociación a control.

- **Solución:** Se añadió el atributo `htmlFor` en el `label` y su correspondiente `id` en el input (ver image_91f939.png).

- **Commit:** [2f20679](https://github.com/SmokePythonCL/GRUPO9-2026-PROYINF/commit/2f20679434d948af30f99f77e5e53a13e84a9b54).

**Responsable:** Kran

**Tiempo empleado:** 1 hora

### **Resultados de re-inspección**

Tras aplicar las correcciones documentadas en los commits [2f20679](https://github.com/SmokePythonCL/GRUPO9-2026-PROYINF/commit/2f20679434d948af30f99f77e5e53a13e84a9b54) y [0dcee1b](https://github.com/SmokePythonCL/GRUPO9-2026-PROYINF/commit/0dcee1bb03d83464a8ededc8b6022cfc6c6d58e9), se ejecutó nuevamente el análisis en SonarCloud. La plataforma confirma la resolución de los issues críticos, lo que resultó en un estado positivo de nuestra puerta de calidad:

<img width="1142" height="587" alt="image" src="https://github.com/user-attachments/assets/a302e583-9248-48a7-a119-4d2ca1bb3ff9" />

Como se observa, el sistema cumple satisfactoriamente con el Quality Gate establecido, validando que las medidas correctivas fueron efectivas y que el código resultante mantiene un estándar de calidad saludable.

**Responsable:** Kran

**Tiempo empleado:** 20 min