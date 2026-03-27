| ID | Requisito (HU) | Estado Actual | Evidencia | Comentario |
| :--- | :--- | :--- | :--- | :--- |
|HU001: Simulacion de prestamo |1.Dado que el cliente prueba diferentes escenarios en el simulador Cuando cuando solicita continuar con la configuracion actual Entonces el sistema debe permitir avanzar al proceso de solicitud del préstamo. 2. Dado un cliente que entra al simulador Cuando el sistema muestre el menu Entonces debera estar la opcion de comparar con otros simuladores | Implementado |Imagen 1| El usuario puede continuar con la simulacion que hizo inicialmente y tambien hay un boton que simula la comparacion con otros simuladores|
|HU002: Firma de documentos  | 1. Dado que el cliente fue aprobado en la evaluación de riesgo Cuando se acceda a la firma de documentos Entonces el sistema debe dar la opcion de autentificar su identidad mediante biometría facial o clave única. 2. Dado que el cliente autenifica su identidad por biometria facial o clave unica Cuando el sistema obtenga las firmas Entonces los documentos serán enviados a la institucion correspondiente. | No implementado  |-| No es posible implementar de momento |
|HU003: Desembolso de prestamo |1. Dado que el cliente completa la firma digital de documentos Cuando se active el prestamo en el sistema Entonces el monto aprobado se transfiere a su cuenta bancaria. 2. Dado que el cliente quiere hacer un prestamo en cualquier dia y cualquier momento Cuando se active el prestamo Entonces el sistema debe estar disponible para hacer la transferencia | No implementado  |-| No es posible implementar de momento |
|HU004: Cobranza | 1. Dado un cliente que esta con pago pendiente Cuando el sistema detecte que 4 dias para la fecha limite Entonces deberá mandar un aviso por correo junto con las instrucciones de como pagar al cliente 2. Dado que un cliente tiene un prestamo activo y quiere recordar cuando es el pago Cuando se inicie sesion con su cuenta Entonces el sistema deberá mostrar un apartado claro y limpio con las fechas limite | No implementado  | - | No es posible implementar de momento|
|HU005: Solicitud  |1. Dado que quiero crear una cuenta de prestamoCL cuando me registre en la pagina entonces el sistema deberá solicitar los datos relevantes para la solicitud de prestamos.2. Dado que el cliente se está registrando en prestamoCL cuando entre al formulario de datos relevantes entonces el sistema deberá tener la opcion de saltarlos por el momento si es que el usuario asi lo necesita | implementado |Imagen 2| Ambos requisitos estan implemntados y despues si el usuario necesita revisar o cambiar el documento puede ir a su perfil a verlo. |
|HU006: Cuenta de usuario | 1. Dado que el cliente cambia su tarjeta de credito cuando quiera cambiar su tajerta manualmente entonces dentro del perfil deberá mostrarse una opcion para cambiar la tarjeta.     2. Dado que el cliente cambió su correo o alguna otra informacion relevante cuando quiera ajustar la nueva informacion entonces dentro de la configuracion de datos deberá poder cambiar está informacion.| Parcialmente implementado  |Imagen 3| Se puede cambiar el correo, el nombre y el numero telefonico, por lo que aun falta poder cambiar la tarjeta |


Imagen 1

<img width="368" height="563" alt="imagen" src="https://github.com/user-attachments/assets/308b2317-2dbb-4411-9136-65cd3fa9d380" />

Imagen 2

<img width="547" height="266" alt="Captura desde 2026-03-26 11-44-10" src="https://github.com/user-attachments/assets/6b1d2414-7c75-41a6-8869-3af5fe0e4747" /> 

Imagen 3

<img width="988" height="339" alt="Captura desde 2026-03-26 11-52-36" src="https://github.com/user-attachments/assets/006f1d30-a628-4d4c-8d39-d3354023d569" />