#Requests

- **Init**
`socket.emit("Init");`

Используется для инициализации соединяния. 
Результат: ответ с id пользователя.

- **JoinRoom**

`socket.emit("JoinRoom");`

Запрос на поиск комнаты.
Результат: ответ с id комнаты.

- **Message**

`socket.emit("Message", message_object)`

Отправка сообщения (текста, или чего-то еще).

- **Leave**

`socket.emit('Leave')`

Покинуть комнату.


