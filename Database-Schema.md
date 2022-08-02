![Database Schema](https://github.com/Patricus/BookFace/blob/main/db-schema.png)

| user            | Nullable? | DataType    |    Key?      | Default Val |
| :-----:         | :-----:   | :-------:   |   :------:   |   :-----:   |
| id              | False     |    int      |  PK(SERIAL)  |    N/A      |
| first_name      | False     | string(30)  |     N/A      |    NO       |
| last_name       | False     | string(30)  |     N/A      |    NO       |
| email           | False     | string(255) |     N/A      |    NO       |
| hashed password | False     | string(255) |     N/A      |    NO       |
| birthday        | False     | string(255) |     N/A      |    NO       |
| bio             | True      | string(101) |     N/A      |    NO       |
| lives_in        | True      | string(255) |     N/A      |    NO       |
| born_from       | True      | string(255) |     N/A      |    NO       |
| profile_pic     | True      | string(255) |     N/A      |    NO       |
| cover_pic       | True      | string(255) |     N/A      |    NO       |

| post            | Nullable? | DataType    |    Key?      | Default Val |
| :-----:         | :-----:   | :-------:   |   :------:   |   :-----:   |
| id              | False     |    int      |  PK(SERIAL)  |    N/A      |
| user_id         | False     |    int      |  FK(user.id) |    NO       |
| title           | False     | string(30)  |     N/A      |    NO       |
| text            | False     |    text     |     N/A      |    NO       |
| image_link      | False     | string(255) |     N/A      |    NO       |
| created_at      | False     | string(255) |     N/A      |    NO       |
| edited_at       | False     | string(255) |     N/A      |    NO       |

| comment         | Nullable? | DataType    |    Key?      | Default Val |
| :-----:         | :-----:   | :-------:   |   :------:   |   :-----:   |
| id              | False     |    int      |  PK(SERIAL)  |    N/A      |
| user_id         | False     |    int      |  FK(user.id) |    NO       |
| post_id         | False     |    int      |  FK(post.id) |    NO       |
| text            | False     |    text     |     N/A      |    NO       |
| created_at      | False     | string(255) |     N/A      |    NO       |
| edited_at       | False     | string(255) |     N/A      |    NO       |

| friend          | Nullable? | DataType    |    Key?      | Default Val |
| :-----:         | :-----:   | :-------:   |   :------:   |   :-----:   |
| id              | False     |    int      |  PK(SERIAL)  |    N/A      |
| user_id         | False     |    int      |  FK(user.id) |    NO       |
| friend_id       | False     |    int      |  FK(user.id) |    NO       |
| accepted        | True      |   boolean   |     N/A      |    FALSE    |
