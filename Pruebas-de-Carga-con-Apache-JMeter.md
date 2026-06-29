¿Qué es Apache JMeter? Es una herramienta de pruebas de carga y rendimiento de software, permite generar evaluaciones que simulan la demanda real sobre un sistema de software para medir su velocidad, escalabilidad y estabilidad bajo estrés.

El objetivo de estas pruebas será encontrar cuellos de botella y determinar cuántos usuarios concurrentes el sistema puede soportar antes de degradarse o fallar.

A manera de referencia y contextualización, se presenta el siguiente plan (Apartado asociado a 3 puntos de la pauta):
<img width="902" height="377" alt="image" src="https://github.com/user-attachments/assets/95b573c8-1903-4088-9edd-75f1b7437e0f" />

Puntos de pauta:

* Plan de pruebas de performance (carga) con Jmeter, Diseño de plan de pruebas de performance (carga), con un mínimo de 3 pruebas diseñadas y la ejecución de una, 10%

* Presentación de Response Time, Presentación de gráfico para ilustrar el logro/no logro de resultado esperado, en carpeta "loadtests/", 4%

* Explicación de resultado esperado de pruebas de performance, Explicación de razonamientos de por qué se alcanza o no el resultado esperado, 8%



---

### **Plan de pruebas**

Responsable: Alejandro, Martina, Matías

El plan de pruebas de performance/carga que ideamos es el siguiente, y ataca el proyecto en varios endpoints y funcionalidades que se verían beneficiadas de estas pruebas:

- **Creación de múltiples usuarios de manera simultánea**: Esta es la prueba trabaja con el endpoint `POST /api/auth/register` y prueba las funcionalidades relacionadas a la historia de usuario HU005 (Solicitud de préstamo, proceso el cual implica crear un nuevo usuario). Pone como foco una de las acciones más comunes que realizaría la página, que es la creación de usuarios. La prueba crearía de forma simultánea un aproximado de 100 cuentas nuevas, las cuales cada una no debería tardar más de 1 segundo. Esta prueba ataca interacción con la base de datos.

- **Consultar detalle de un préstamo**: Esta prueba trabaja con el endpoint `GET /api/loans/:id`, testeando las funcionalidades relacionadas a la historia de usuario HU007 (Historial de préstamos ya otorgados). La prueba tendría por objetivo sobrecargar de consultas al servidor, de manera simultánea, poniendo a prueba la capacidad de respuesta en consultas a las bases de datos, así como los mecanismos de atomicidad de consultas, resistencia a caídas y tiempo de respuesta: realizaríamos un total de 100 consultas, cada una para un usuario distinto, y el tiempo de respuesta para cada uno de ellos no debería ser mayor a 1 segundo.

- **Simulación de múltiples montos sin registro de usuario**: Esta es la prueba que será implementada. Trabaja con el endpoint `POST /api/loans/` y prueba las funcionalidades relacionadas a la historia de usuario HU001 (Simulación de préstamo sin cuenta creada). El plan es ___

Tiempo empleado: ~30 minutos

### **Presentación de Response Time**

Responsable: Alejandro, Martina, Matías

Tiempo empleado: ~15 minutos

### **Resultados**

Responsable: Alejandro, Martina, Matías

Tiempo empleado: ~1 hora