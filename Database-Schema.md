
# Models

## Users

| Column           | Data Type     | Details                   |
| ---------------- | ------------- | ------------------------- |
| `id`             | integer       | not null, primary key     |
| `username`       | string        | not null, indexed, unique |
| `password_digest`| string        | not null                  |
| `session_token`  | string        | not null, indexed, unique |
| `avatar_url`     | string        |                           |
| `display_name`   | string        | default = username        |
| `online_status`  | boolean       | default = false           |
| `timestamp`      | timestamp     | not null                  |

## Messages

| Column           | Data Type     | Details                   |
| ---------------- | ------------- | ------------------------- |
| `id`             | integer       | not null, primary key     |
| `body`           | text          | not null                  |
| `channel_id`     | integer       | not null, foreign key     |
| `author_id`      | integer       | not null, foreign key     |
| `timestamp`      | timestamp     | not null                  |

## Servers

| Column           | Data Type     | Details                   |
| ---------------- | ------------- | ------------------------- |
| `id`             | integer       | not null, primary key     |
| `name`           | text          | not null                  |
| `creator_id`     | integer       | not null, foreign key     |
| `image_url`      | string        | server logo (optional)    |
| `timestamp`      | timestamp     | not null                  |

## Channels

| Column           | Data Type     | Details                   |
| ---------------- | ------------- | ------------------------- |
| `id`             | integer       | not null, primary key     |
| `name`           | text          | not null, default=general |
| `server_id`      | integer       | not null, foreign key     |
| `timestamp`      | timestamp     | not null                  |

# Association Tables

## Server Memberships

| Column           | Data Type     | Details                   |
| ---------------- | ------------- | ------------------------- |
| `id`             | integer       | not null, primary key     |
| `server_id`      | integer       | not null, foreign key     |
| `member_id`      | integer       | not null, foreign key     |

## Friendships

| Column           | Data Type     | Details                   |
| ---------------- | ------------- | ------------------------- |
| `id`             | integer       | not null, primary key     |
| `user_id`        | integer       | not null, foreign key     |
| `friend_id`      | integer       | not null, foreign key     |
| `accepted`       | boolean       | not null, default=false   |
