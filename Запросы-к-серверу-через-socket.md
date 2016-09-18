#Requests

- **Init**

`socket.emit("Auth", access_token_json);`

Самый первый, обязательный запрос.
**access_token_json** - обязательный параметр, в формате {token: 'FFF000'}, где 'FFF000' - токен полученный при авторизации.

- **GetRoomsList**

`socket.emit("GetRoomsList");`

Получить список всех комнат пользователя.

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


