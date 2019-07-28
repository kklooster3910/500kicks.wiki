users:

| column          | d_type   | constraints               |
|-----------------|----------|---------------------------|
| id              | integer  | not null, primary key     |
| username        | string   | not null, indexed, unique |
| email           | string   | not null, indexed, unique |
| password_digest | string   | not null                  |
| image_url       | string   |                           |
| session_token   | string   | not null, indexed, unique |
| created_at      | datetime | not null                  |
| updated_at      | datetime | not null                  |

photographs:

| column          | d_type   | constraints                    |
|-----------------|----------|--------------------------------|
| id              | integer  | not null, primary key, indexed |
| title           | string   | not null, indexed              |
| photographer_id | integer  | not null, indexed, foreign key |
| created_at      | datetime | not null                       |
| updated_at      | datetime | not null                       |

likes:

| column          | d_type   | constraints                    |
|-----------------|----------|--------------------------------|
| id              | integer  | not null, primary key, indexed |
| photo_id        | integer  | not null, unique, indexed, foreign key |
| photographer_id | integer  | not null, indexed, foreign key |
| created_at      | datetime | not null                       |
| updated_at      | datetime | not null                       |

comments:

| column        | d_type   | constraints                    |
|---------------|----------|--------------------------------|
| id            | integer  | not null, primary key, indexed |
| body          | text     | not null                       |
| photograph_id | integer  | not null, indexed, foreign key |
| commentor_id  | integer  | not null, indexed, foreign key |
| created_at    | datetime | not null                       |
| updated_at    | datetime | not null                       |

follows:

| column        | d_type   | constraints                    |
|---------------|----------|--------------------------------|
| id            | integer  | not null, primary key, indexed |
| following_id  | integer  | not null, foreign key, indexed, unique |
| created_at    | datetime | not null                       |
| updated_at    | datetime | not null                       |