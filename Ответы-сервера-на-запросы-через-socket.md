# Response

- **UserId**

`socket.on('UserId', function( JSON_userId ) { ... });`

Ответ на Init: JSON_userId == {user_id: "id"}

- **RoomId** 

`socket.on('RoomId', function( Json_roomId ) { ... });`

Ответ на JoinRoom : JSON_roomrId == {room_id: "id"}

- **RoomsList**

`socket.on('RoomInfo', function( rooms_json ) { ... });

Ответ на 'GetRoomsList'. rooms_json == `[ { room_id: "", users:[ {username:"", user_pic:""} ] } ]`

- **Message**

`socket.on('Message', function( JSON_message ) { ... });`

Сообщение от другого клиента. JSON_message == {id:"", data:"", date:"", user_id:""}

- **Dialog**

`socket.on('Dialog', function( JSON_dialog ) { ... });`

Весь диалог в формате  JSON_dialog == [{id:"", data:"", date:"", user_id:"", room_id: ""}, {  ...  }]
