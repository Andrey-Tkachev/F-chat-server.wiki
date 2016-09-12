#Message Model
### Fields
- id (type: id)
- data (type: string)
- date (type: date)
- room_id (type: id) 
- user_id (type: id)

# Room Model
### Fields 
- id (type: id)
- users (type: array of ids)
- status ('full', 'empty', 'wait', 'dead')

# User Model
### Fields
- id
- nick (type: string)