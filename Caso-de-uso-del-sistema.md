Proyecto	Ihome
Versión	1.0.0 beta

Dependencias	1)	Proporcionar un ambiente de comercio seguro de inmuebles
                2)	Gestionar la compra y venta de inmuebles de forma eficiente
                3)	Conocer las preferencias de los usuarios al momento de realizar una compra
                4)	Brindar un servicio de intermediario en la compra y venta de inmuebles
Precondición	El usuario debe realizar un registro previo con los datos indicados y validados por el sistema de registro. 

Descripción	Este sistema se comportará de la forma indicada en el siguiente caso de uso, una vez el sistema te permita registrarte con los datos 
                validados se podrá realizar la acción de compra o venta de inmuebles.
Secuencia 
normal	        1)	Se ingresa a la app.
                2)	El sistema te pide realizar un registro. 
                3)	Ingresas los datos solicitados en el registro.
                4)	Validación de datos proporcionados.
                5)	Confirmación de datos y activación de acceso.
                6)	El sistema permite el acceso como nuevo usuario.
                7)	Se permite al usuario comprar o vender inmuebles.
                8)	El sistema ofrece acción de intermediario o permite la interacción directa entre usuarios.
                9)	El sistema confirma la transacción para evitar sobreventa.
               10)	El sistema informa a los interesados la disponibilidad del inmueble.

Postcondición	Una vez realizada la acción de compra o venta el sistema registra el inmueble como no vendido solicitando la confirmación de ambas 
                partes.

Excepciones	1)	Datos inválidos: el sistema manda un SMS de error en el tipo de dato registrado marcándolo.
                2)	Datos no aprobados: el sistema registra los datos y manda a corregir la información del usuario.
                3)	Usuario no confirma la operación: el sistema toma un tiempo y lo valida con el otro usuario.
                4)	No se realiza la operación: el sistema da la opción de cancelar la operación.

Comentarios	La gestión eficiente de la compra y venta de inmuebles es dependiente en un 50% a la disposición de los usuarios de manera a que cumplan 
                con los requisitos establecidos por el sistema
