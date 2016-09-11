# Response

- **UserId**

`socket.on('UserId', function( user_id ) { ... });`

Ответ на Init

- **RoomId** 

`socket.on('RoomId', function( RoomId ) { ... });`

Ответ на JoinRoom.

- **Message**

`socket.on('Message', function( JSON_message ) { ... });`

Новое сообщение, в формате json, c полями модели Message.