#Especificación de requerimientos

El presente documento describe las funciones que conforman el prototipo de entrega para la clase de Administración de Proyectos de Software. La propuesta consiste en desarrollar un chatbot que le facilite al usuario el poder realizar compras dentro de Amazon utilizando lenguaje natural para poder mantener una conversación con el bot.

###Requerimientos

* El sistema debe tener instalado Nodejs para correr el servidor local y un administrador de paquetes para instalar dependencias futuras
* El sistema debe contar con acceso a internet. 
* El sistema debe vincularse con la API de Facebook Developers.
* El sistema debe poder hacer uso de la API de Amazon para realizar búsquedas de productos
* El sistema puede procesar y reconocer imágenes usando la API de Amazon Rekognition.
* El sistema puede reconocer palabras e intuitivamente dar respuesta a lo que se esta pidiendo utilizando la API wit.AI

###Requisitos de usuarios
Unicamente contar con un dispositivo con acceso a Internet y una cuenta válida y activa en Facebook

        
###Requisitos funcionales
* Permitir la conexión de mensajería con el usuario a través de Facebook
* Recibir el input de entrada (texto) del usuario, en lenguaje natural, y procesarlo
* Realizar las preguntas necesarias para asegurarse del producto a buscar
* Mostrar catálogo de artículos sugeridos, en los cuales se exhibirá: imagen, nombre del producto, descripción, nombre del anunciante, calificación y precio.
* Admitir la carga de imágenes por el usuario, donde automáticamente se procesará y se arrojará las sugerencias encontradas



###Requisitos no funcionales
* El uso del chabot será gratuito
* El sistema deberá estar disponible cuando el usuario lo requiera
* La accesibilidad al chat deberá funcionar desde cualquier navegador, sea en web o en móvil
* La interfaz donde se muestran los artículos será amigable para el usuario, considerando su grata experiencia como prioridad
* La interacción entre el usuario y el bot debe ser sencilla, y no rebasará más de 3 mensajes intercambiados para mostrar el catálogo de artículos sugeridos
* El rendimiento deberá ser tal que permita una visualización veloz de las recomendaciones







