## Database Schema

### Users

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| session_token   | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

### Listings

| Column name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | primary key, not null, unique  |
| user_id     | integer   | foreign key, not null, indexed |
| price       | integer   | not null                       |
| state       | string    | not null                       |
| city        | string    | not null                       |
| zip_code    | integer   | not null                       |
| address     | string    | not null                       |
| est_payment | integer   | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

### Overviews

| Column name    | Data Type | Details                        |
|----------------|-----------|--------------------------------|
| id             | integer   | primary key, not null, unique  |
| listing_id     | integer   | foreign key, not null, indexed |
| time_on_dillow | integer   | not null                       |
| views          | integer   | not null                       |
| saves          | integer   | not null                       |
| description    | string    | not null                       |
| created_at     | datetime  | not null                       |
| updated_at     | datetime  | not null                       |

### Facts and Features

| Column name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | primary key, not null, unique  |
| listing_id  | integer   | foreign key, not null, indexed |
| type        | string    | not null                       |
| bedrooms    | integer   | not null                       |
| bathrooms   | integer   | not null                       |
| year_built  | integer   | not null                       |
| heating     | string    |                                |
| cooling     | string    |                                |
| parking     | string    | not null                       |
| lot         | string    | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |