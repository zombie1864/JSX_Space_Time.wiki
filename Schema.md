## Database Table Using PostGreSQL 
- The Schema is created using Ruby on Rails MVC framework with PostGreSQL 
`Users`
| column_name | data_type | description | conditions |
|-------------|-----------|-------------|-------------|
|   `id`        |  Integer  |   Primary key   |   null: false   |
| `first_name`       | String    | user first namemail  |   null: false   |
| `last_name`       | String    | user last name  |   null: false   |
| `email`       | String    | user email  |  null: false, indexed, and unique: true   |
|`password_digest`| String | User_Auth   |   null: false   |
|`session_token`|  String  | User_Auth   |   null: false, indexed, and unique: true   |