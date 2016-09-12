#Requests

- **Init**

`socket.emit("Init");`

`socket.emit("Init", nickname);`

Используется для инициализации соединяния. 
**Параметр nickname не обязательный**. 
Формат nickname: {nickname: "some_name"}

Результат: событие UserId с id пользователя.

- **JoinRoom**

`socket.emit("JoinRoom");`

`socket.emit("JoinRoom", room_id);`

Запрос на **поиск** комнаты **или** подключение **к уже известной** с id == room_id.
Результат: событие RoomId с id комнаты. (см. response events)

- **GetDialog**
  
`socket.emit("GetDialog");`
Получить всю историю сообщений. (См. response event Dialog)

- **Message**

`socket.emit("Message", Json_message);`

Отправка сообщения в формате {data: "message data"}.

- **Leave**

`socket.emit('Leave')`

Покинуть комнату.


