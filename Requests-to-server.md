#Requests
- **Init**
`socket.send("Init");`

Используется для инициализации соединяния. 
Результат: ответ с id пользователя.

- **JoinRoom**

`socket.send("JoinRoom");`
Запрос на поиск комнаты.
Результат: ответ с id комнаты.

- **Message**

`socket.emit("Message", message_object)`

Отправка сообщения (текста, или чего-то еще).

- **Leave**

`socket.send('Leave')`

Покинуть комнату.


