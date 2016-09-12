#Requests

- **Init**

`socket.emit("Init");`

Используется для инициализации соединяния. 
Результат: ответ с id пользователя.

- **JoinRoom**

`socket.emit("JoinRoom");`

Запрос на поиск комнаты.
Результат: ответ с id комнаты. (см. response events)

- **GetDialog**
  
`socket.emit("GetDialog");`
Получить всю историю сообщений. (См. response event Dialog)

- **Message**

`socket.emit("Message", Json_message);`

Отправка сообщения в формате {data: "message data"}.

- **Leave**

`socket.emit('Leave')`

Покинуть комнату.


