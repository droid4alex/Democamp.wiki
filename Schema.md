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

## `teams`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `name`               | string    | not null                       |
| `description`        | string    | not null                       |
| `owner_id`           | integer   | not null                       |
| `member_id`          | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `member_id` references `users`
+ index on `member_id`

## `projects`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `title`              | string    | not null                       |
| `description`        | string    | not null                       |
| `owner_id`           | integer   | not null                       |
| `member_id`          | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `member_id` references `users`
+ index on `member_id`
  
## `team_todos`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `title`              | string    | not null                       |
| `body`               | string    | not null                       |
| `status`             | boolean   | not null                       |
| `team_id`            | integer   | not null, indexed, foreign key |
| `assignee_id`        | string    | not null, indexed, foreign key |
| `due_date  `         | datetime  | not null                       |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `team_id` references `teams`, `assignee_id` references `users`
+ index on `team_id`, `assignee_id`

## `team_posts`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `title`              | string    | not null                       |
| `body`               | string    | not null                       |
| `team_id`            | integer   | not null, indexed, foreign key |
| `author_id`          | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `team_id` references `teams`, `author_id` references `users`
+ index on `team_id`, `author_id`

## `team_replies`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `title`              | string    | not null                       |
| `body`               | string    | not null                       |
| `post_id`            | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `post_id` references `team_posts`
+ index on `post_id`

## `project_todos`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `title`              | string    | not null                       |
| `body`               | string    | not null                       |
| `status`             | boolean   | not null                       |
| `project_id`         | integer   | not null, indexed, foreign key |
| `assignee_id`        | string    | not null, indexed, foreign key |
| `due_date  `         | datetime  | not null                       |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `project_id` references `projects`, `assignee_id` references `users`
+ index on `project_id`, `assignee_id`

## `project_posts`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `title`              | string    | not null                       |
| `body`               | string    | not null                       |
| `project_id`         | integer   | not null, indexed, foreign key |
| `author_id`          | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `project_id` references `projects`, `author_id` references `users`
+ index on `project_id`, `author_id`

## `project_replies`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `title`              | string    | not null                       |
| `body`               | string    | not null                       |
| `post_id`            | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `post_id` references `project_posts`
+ index on `post_id`