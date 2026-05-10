### 03/05/2026

- Para la HU a desarrollar en este hito se selecciona la HU010: Seguimiento de solicitud, basado en el Planing Poker que tuvo una puntuación estimada de 3.

- Se realiza una pequeña limpieza del repositorio, deshaciéndonos de `mock-api.js`

- Se actualiza `index.js` para un formateo de las apis a REST.

- Se identifican de manera mas clara los endpoints.

- Se hace espera de la rubrica del hito 3 para mejor guía del desarrollo de pruebas.

### 04/05/2026

- Plazo de entrega del Hito se modifica para el Domingo 10 de Mayo.

<img width="1016" height="435" alt="image" src="https://github.com/user-attachments/assets/ef90cf6f-2fdf-4b82-8cc6-aebfc1490e28" />


- Se libera rúbrica del Hito 3

<img width="1333" height="693" alt="image" src="https://github.com/user-attachments/assets/e15cb65c-d767-43df-99a8-f3f387a7a7e8" />


- Se dividen tareas de HU y testeo en el equipo.

- Se programa reunión de definición de endpoints y pruebas asociadas.


### 07/05/2026

- Se definen completamente las tareas y responsabilidades de cada integrante!

#### Para la nueva HU:

La historia de usuario a implementar en este hito será HU010: Seguimiento de solicitud. Tareas que debemos cubrir

- Desarrollo e incorporación en main

- justifiación de la elección de la HU010

- Tareas que conllevaron la implementacion de la HU010

Desarrollador: Kran Olivares.



#### Para las pruebas unitarias:

- Se identifican los siguientes endpoints:
    - POST /api/loans (con dryRun: true): Asociado a la HU001 (Simulación). Permite calcular cuotas sin persistir datos.

    - POST /api/loans (sin dryRun): Asociado a la HU005 (Envío/Creación). Permite la creación formal de una solicitud de préstamo.

    - GET /api/loans: Asociado a la HU007 (Listado historial). Permite obtener la lista de préstamos del usuario autenticado.

    - GET /api/loans/:id: Asociado a la HU007 (Detalle de préstamo). Permite visualizar la información detallada de una solicitud específica.

- Se identifican las siguientes pruebas:

    - Prueba 1: Simulación de Préstamo: Asociada al endpoint POST /api/loans, valida que el cálculo de monthly y total sea coherente. Desarrollador: Matias Romo.

    - Prueba 2: Creación y Autorización: Asociada al endpoint POST /api/loans, valida la creación exitosa (201) con ID de formato L-... y restringe accesos sin token (401). Desarrolladora: Martina Madrid.

    - Prueba 3: Historial de Préstamos: Asociada al endpoint GET /api/loans, valida que la lista contenga campos de fecha, montos y estado, asegurando el orden cronológico. Desarrollador: Alejandro Ortiz.

    - Prueba 4: Detalle de Préstamo: Asociada al endpoint GET /api/loans/:id, valida la visualización completa de campos y el manejo de errores 404 para IDs inexistentes o de otros usuarios. Desarrollador: Vicente Jiménez.

- Se establece metodología del desarrollo de cada prueba:

    - Creación de ramas según nomenclatura acordada: tests/<tema>-<nombre>.

    - Definición de clases de equivalencia y valores frontera para la documentación en README_tests.md.

    - Implementación de los scripts de prueba utilizando la librería requests y el framework unittest en Python.

    - Integración a main mediante Pull Request (PR).

### 09/05/2026

- Se implementa la HU010: Seguimiento de solicitud en el commit [0a8d172](https://github.com/SmokePythonCL/GRUPO9-2026-PROYINF/commit/0a8d1727aab96003c7ed3f50c443b4e8bf0dcc52) con un tiempo de desarrollo aproximado de 4 hrs.

- Realiza el merge de dos tests:

    - Prueba 2: Creación y Autorización; Desarrolladora: Martina Madrid. Tiempo Empleado de implementación:  5 Horas aprox.
    
    <img width="580" height="294" alt="test-loan-completo" src="https://github.com/user-attachments/assets/6623e478-3f47-454b-83a8-f88d50da7327" />

    - Prueba 4: Detalle de Préstamo; Desarrollador: Vicente Jiménez. Tiempo Empleado de implementación: 9hrs aproximadamente repartida en dos dias
    
    <img width="430" height="370" alt="test_loan_detail_result" src="https://github.com/user-attachments/assets/3e5e9b37-c2a5-45ca-a99b-1e44a81b8606" />


### 10/05/2026

- Se completa el merge de pruebas unitarias.
- Se generan pullrequests exitosos. Solo una rama presenta problemas por desconocimiento de la funcionalidad, se logra solucionar agregando los archivos necesarios a la rama principal.

- Hoy tambien, se realiza el merge de dos tests:
    
    - Prueba 1:  Correctitud en cálculo de monto y total (HU001); Desarrollador: Matias Romo. Tiempo Empleado de implementación:  8 Horas aprox

<img width="1507" height="933" alt="image" src="https://github.com/user-attachments/assets/1edb305c-421c-48ba-8878-ac08c5dcbf66" />

    - Prueba 3: Historial de préstamos (HU007). Desarrollador: Alejandro Ortiz. Tiempo Empleado de Implementación: 7 Hrs aproximado.


<img width="1068" height="142" alt="image" src="https://github.com/user-attachments/assets/9f8f9d91-1d56-4279-9d76-969aab258ce4" />


- Se realizan los ultimos checkeos
- El trabajo se encuentra listo para presentar
