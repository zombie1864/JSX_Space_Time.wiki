## Database Table Using PostGreSQL 
- The Schema is created using Ruby on Rails MVC framework with PostGreSQL 
`Users`
| column_name | data_type | description | conditions
|-------------|-----------|-------------|-------------|
|   id   |  Integer  |   Primary key   |   null: false   |
| First_name       | String    | user first namemail  |   null: false   |
| Last_name       | String    | user last name  |   null: false   |
| Email       | String    | user email  |  null: false, indexed, and unique: true   |
|donation_token| Integer  | donation from user|   Primary key   | 
|Password_digest| String | User_Auth   |   null: false   |
|Session_token|  String  | User_Auth   |   null: false, indexed, and unique: true   |