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
   npm i websocket > 
   npm i socket.io > 
   npm i express > 
   npm i colors > 
* Finalmente en el terminal haremos uso del siguiente comando:

[Nuria Gonzalez](https://github.com/gonzaleznuria12)
# Licencia
![Captura desde 2023-07-03 15-49-27](https://github.com/gonzaleznuria12/LTAW-Practicas/assets/99330389/42a4a867-15bb-486b-9b87-e57c052b6d39)



