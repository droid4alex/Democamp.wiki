# Postgres Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `name`            | string    | not null                  |
| `role`            | string    | not null                  | 
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `email, unique: true`
+ index on `session_token, unique: true`

## `projects`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `title`              | string    | not null                       |
| `description`        | string    | not null                       |
| `show_as_team`       | boolean   | not null                       |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

## `teams`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

## `todos`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `title`              | string    | not null                       |
| `body`               | text      | not null                       |
| `status`             | boolean   | not null                       |
| `project_id`         | integer   | not null, indexed, foreign key |
| `assignee_id`        | string    | not null, indexed, foreign key |
| `start_date`         | datetime  | not null                       |
| `end_date`           | datetime  | not null                       |

+ project_id references `projects`, `assignee_id` references `users`
+ index on `project_id`, `assignee_id`

## `messages`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `title`              | string    | not null                       |
| `body`               | text      | not null                       |
| `project_id`         | integer   | not null, indexed, foreign key |
| `author_id`          | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ project_id references `projects`, `author_id` references `users`
+ index on `project_id`, `author_id`

## `replies`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `body`               | text      | not null                       |
| `message_id`         | integer   | not null, indexed, foreign key |
| `author_id`          | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |

+ `message_id` references `messages`, `author_id` references `users`
+ index on `message_id`, `author_id`

## `user-project`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `user-id`            | integer   | not null, primary key          |
| `project-id`         | integer   | not null, primary key          |

+ `user-id` references `users`, `project_id` references `projects`
+ index on `user-id`, `project_id`