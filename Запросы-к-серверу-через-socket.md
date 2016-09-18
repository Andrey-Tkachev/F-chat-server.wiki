#Requests

- **Auth**

`socket.emit("Auth", access_token_json);`

Самый первый, обязательный запрос.
**access_token_json** - обязательный параметр, в формате {token: 'FFF000'}, где 'FFF000' - токен полученный при авторизации.

- **GetRoomsList**

`socket.emit("GetRoomsList");`

Получить список **всех** комнат пользователя.

- **JoinRoom**

`socket.emit("JoinRoom");`

`socket.emit("JoinRoom", room_json);`

Запрос на **поиск** комнаты **или** подключение **к уже известной** с id == room_json.room_id
room_json == `{ room_id: 'someid'}`
Результат: событие RoomId с id комнаты. (см. response events)

- **SearchUser**

`socket.emit("SearchUser", user_info_json);`

Поиск пользователей, по первым буквам username. 

user_info_json == `{username_pref: "user..."}`

- **SearchUser**

`socket.emit("SearchUser", user_info_json);`

Поиск пользователей, по первым буквам username. 

user_info_json == `{username_pref: "user..."}`


- **CreateRoom**
  
`socket.emit("CreateRoom", room_json);`

Создать комнату для общения с пользователями из **room_json.users**

`room_json == {room_name: "", users:[{username: "somename"}]}`, где "somename" - существующие username's.

- **Message**

`socket.emit("Message", Json_message);`

Отправка сообщения в формате {data: "message data"}.

- **Leave**

`socket.emit('Leave')`

Покинуть комнату.


