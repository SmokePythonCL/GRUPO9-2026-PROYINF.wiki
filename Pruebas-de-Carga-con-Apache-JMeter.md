¿Qué es Apache JMeter? Es una herramienta de pruebas de carga y rendimiento de software, permite generar evaluaciones que simulan la demanda real sobre un sistema de software para medir su velocidad, escalabilidad y estabilidad bajo estrés.

El objetivo de estas pruebas será encontrar cuellos de botella y determinar cuántos usuarios concurrentes el sistema puede soportar antes de degradarse o fallar.

A manera de referencia y contextualización, se presenta el siguiente plan (Apartado asociado a 3 puntos de la pauta):

<img width="902" height="377" alt="image" src="https://github.com/user-attachments/assets/95b573c8-1903-4088-9edd-75f1b7437e0f" />

Puntos de pauta:

* Plan de pruebas de performance (carga) con Jmeter, Diseño de plan de pruebas de performance (carga), con un mínimo de 3 pruebas diseñadas y la ejecución de una, 10%

* Presentación de Response Time, Presentación de gráfico para ilustrar el logro/no logro de resultado esperado, en carpeta "Proyecto/loadtests/", 4%

* Explicación de resultado esperado de pruebas de performance, Explicación de razonamientos de por qué se alcanza o no el resultado esperado, 8%



---

### **Plan de pruebas**

Responsable: Alejandro, Martina, Matías

El plan de pruebas de performance/carga que ideamos es el siguiente, y ataca el proyecto en varios endpoints y funcionalidades que se verían beneficiadas de estas pruebas:

- **Creación de múltiples usuarios de manera simultánea**: Esta es la prueba trabaja con el endpoint `POST /api/auth/register` y prueba las funcionalidades relacionadas a la historia de usuario HU005 (Solicitud de préstamo, proceso el cual implica crear un nuevo usuario). Pone como foco una de las acciones más comunes que realizaría la página, que es la creación de usuarios. La prueba crearía de forma simultánea un aproximado de 300 cuentas nuevas, las cuales cada una no debería tardar más de 1 segundo. Esta prueba ataca interacción con la base de datos.

Consulta: `POST /api/auth/register`, 300 requests

Resultado esperado: Creación de usuarios simultáneamente, y todas las consultas terminadas en menos de 1 segundos.

- **Consultar detalle de un préstamo**: Esta prueba trabaja con el endpoint `GET /api/loans/:id`, testeando las funcionalidades relacionadas a la historia de usuario HU007 (Historial de préstamos ya otorgados). La prueba tendría por objetivo sobrecargar de consultas al servidor, de manera simultánea, poniendo a prueba la capacidad de respuesta en consultas a las bases de datos, así como los mecanismos de atomicidad de consultas, resistencia a caídas y tiempo de respuesta: realizaríamos un total de 1000 consultas, cada una para un usuario distinto, y el tiempo de respuesta para cada uno de ellos no debería ser mayor a 60 segundos.

Consulta: `GET /api/loans/:id`, 1000 requests.

Resultado esperado: Consultas de datos del usuario exitosas, todas realizadas en un t de menos de 60 segundos.

- **Simulación de múltiples montos sin registro de usuario**: Esta es la prueba que será implementada. Trabaja con el endpoint `POST /api/loans/` y prueba las funcionalidades relacionadas a la historia de usuario HU001 (Simulación de préstamo sin cuenta creada). El plan es realizar un aproximado de 1500-2000 requests de simulación de montos de préstamo.

Consulta: `POST /api/loans/`, 1500 requests.

Resultado esperado: Simulaciones de montos exitosas, todas realizadas en un t de menos de 60 segundos.

Tiempo empleado: ~30 minutos

### **Presentación de Response Time**

Los gráficos resultantes de la prueba se encuentran en `Proyecto/loadtests/gráficos/`. Aquí uno representativo. Se puede ver que cada una de las request se realizó sin problema, y no hubo ningún error.

<img width="1533" height="645" alt="grafico-1" src="https://github.com/user-attachments/assets/ec057f2e-bdfc-40f5-a439-b5a4a4166eb3" />


Podemos encontrar información más detallada de la prueba en `Proyecto/loadtests/detalle`.

Responsable: Alejandro, Martina, Matías

Tiempo empleado: ~15 minutos

### **Resultados**

Como se puede ver en el resultado adjunto, la página superó sin problemas esta prueba de carga. El rendimiento fue peor de lo esperado. Analizando los datos entregados en una tabla Overview, en promedio cada request tardó 3.48 milisegundos, el 99% tardó menos de 7.00 milisegundos, sin embargo la ejecución de las 1756 consultas tardó aproximadamente dos minutos, lo cual es más del minuto que esperábamos. El rendimiento sigue siendo bastante efectivo y rápido, además de lograr realizarse cada una de las consultas sin problemas ni errores, pero tal vez nuestra estimación fue poco realista. La apreciación final es que el resultado es bastante bueno y suficiente para los requerimientos del proyecto. Pensamos, además, que las consultas se realizaron sin ningún problema ya que esta función de nuestro proyecto no implica mucho esfuerzo técnico ni interactúa con muchas funcionalidades simultáneamente. La naturaleza liviana de esta funcionalidad (consultas simples sin interacciones complejas) justifica estos excelentes tiempos sin errores. La prueba confirma que esta área del código es robusta, eficiente y resistente a la carga aplicada.

<img width="1528" height="312" alt="image" src="https://github.com/user-attachments/assets/78ec9367-672d-484e-837e-ecb70eac1335" />


Responsable: Alejandro, Martina, Matías

Tiempo empleado: ~1 hora