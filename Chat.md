
![my-hero-academia-1580210071](https://github.com/gonzaleznuria12/LTAW-Practicas/assets/99330389/77a38957-a7e1-47fa-85c2-f112182bd451)

# Documentacion tecnica


Hacer una aplicación Web de Chat, en el que múltiples usuarios puedan hablar entre sí a través del Navegador. La aplicación consiste en un programa servidor hecho en node.js, al que se conectan los clientes desde los navegadores. Cada vez que un usuario se conecte al servidor se le enviará un mensaje de bienvenida, que sólo él verá, y aunciará al resto de participantes que se ha conectado alguien nuevo
> 
Para el intercambio de datos entre los clientes y el servidor se utilizará la biblioteca socket.io. Además, la aplicación web se desarrollará utilizando el paquete express de Node.

# Servidor
Cada mensaje enviado por uno de los participantes será visible para el resto. El servidor se encargará de esta tarea. Además, el servidor responderá a estos comandos especiales. La respuesta sólo la verá el cliente que haya enviado el comando (El resto NO lo verán)
       * /help: Mostrará una lista con todos los comandos soportados
       * /list: Devolverá el número de usuarios conectados
       * /hello: El servidor nos devolverá el saludo
       * /date: Nos devolverá la fecha

Cuando el servidor detecta que llega un mensaje que empieza por el carácter '/', lo interpretará como un comando y lo procesará (pero no lo enviará al resto de usuarios del chat). El resto de mensjaes que no sean comandos sí los re-enviará a los participantes del chat.
# Cliente
En la parte del cliente declararemos la funcion de audio con un tono para que cuando se envie un mensaje este suene, por otro lado tambien declararemos una constante username, la cual sera el nombre del usuario que introduciremos, y la constante msg_entry, esta sirve para que cuando se envie un nuevo mensaje este se visualice por pantalla y se elimina del recuerdo.
# Funcionamiento
* Primero descargaremos la tienda.
* Haremos uso de los siguiente comandos para instalar los modulos necesarios:
   npm install > 
   npm i colors > 
   npm i express > 
   npm i socket.io > 
![Captura de Pantalla 2023-07-07 a las 9 08 11](https://github.com/gonzaleznuria12/LTAW-Practicas/assets/99330389/41ff8f8a-d4a2-44ff-b881-0f25e6b06dd9)
![Captura de Pantalla 2023-07-07 a las 9 07 29](https://github.com/gonzaleznuria12/LTAW-Practicas/assets/99330389/4da6ef42-b62d-4a42-a588-6f5052769e55)
![Captura de Pantalla 2023-07-07 a las 9 06 40](https://github.com/gonzaleznuria12/LTAW-Practicas/assets/99330389/235292dd-6b7c-4ba0-a521-dfab896b5a5a)

* Finalmente en el terminal haremos uso del siguiente comando:

![Captura de Pantalla 2023-07-07 a las 9 06 40](https://github.com/gonzaleznuria12/LTAW-Practicas/assets/99330389/3a6e6dda-a3eb-4d82-bb95-91e75651999a)


[Nuria Gonzalez](https://github.com/gonzaleznuria12)
# Licencia
![Captura desde 2023-07-03 15-49-27](https://github.com/gonzaleznuria12/LTAW-Practicas/assets/99330389/42a4a867-15bb-486b-9b87-e57c052b6d39)
> 
Finalmente adjunto una foto de como se vería el chat:

![Captura de Pantalla 2023-07-07 a las 9 18 01](https://github.com/gonzaleznuria12/LTAW-Practicas/assets/99330389/361b2931-66c7-4df5-b421-f14779dbe429)

# Autores:
> 
[Nuria Gonzalez](https://github.com/gonzaleznuria12)
# Licencia
![Captura desde 2023-07-03 15-49-27](https://github.com/gonzaleznuria12/LTAW-Practicas/assets/99330389/42a4a867-15bb-486b-9b87-e57c052b6d39)
