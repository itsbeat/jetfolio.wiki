# Avaiable Api list

| Path               | Type | Input    | params      | Response Data | Auth | Implemented | Description                 |
|--------------------|------|----------|-------------|---------------|------|-------------|-----------------------------|
| /users             | GET  | -        | -           | User[]        | Y    | Y           | return a list of all user   |
| /users             | POST | User     | -           | -             | N    | Y           | Create a new user           |
| /users/{id}        | GET  |          | id: user_id | User          | Y    | Y           | Return the user's main info |
| /user/{id}         | PUT  | User     | id: user_id | -             | Y    | Y           | Modifies user's info        |
| /user/profile/{id} | GET  | -        | id: user_id | UserInfo      | Y    | Y           | Return all user's info      |
| /user/edit         | POST | UserInfo | -           | -             | Y    | Y           | Modifies all user's info    |
| /projects          | GET  | -        | -           | Project[]     | N    | Y           | Return all projects         |