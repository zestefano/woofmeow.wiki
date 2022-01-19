## User

| Column name    | Data Type     | Details               |
|----------------|---------------|-----------------------|
| id             | int           | not null, primary key |
| username       | string        | not null, unique      |
| firstName      | string        | not null              |
| lastName       | string        | not null              |
| email          | string        | not null              |
| hashedPassword | string.binary | not null              |
| created_at     | datetime      | not null              |
| updated_at     | datetime      | not null              |

## Sitter

| Column name    | Data Type     | Details               |
|----------------|---------------|-----------------------|
| id             | int           | not null, primary key |
| dog            | boolean       |                       |
| cat            | boolean       |                       |
| exotic         | boolean       |                       |
| about          | text          | not null              |
| zipcode        | int.          | not null              |
| userId         | int           | not null, foreign key |
| created_at     | datetime      | not null              |
| updated_at     | datetime      | not null              |

## Photo

| Column name    | Data Type     | Details               |
|----------------|---------------|-----------------------|
| id             | int           | not null, primary key |
| url            | string        | not null              |
| sitterId       | int           | not null, foreign key |
| created_at     | datetime      | not null              |
| updated_at     | datetime      | not null              |

## Booking

| Column name    | Data Type     | Details               |
|----------------|---------------|-----------------------|
| id             | int           | not null, primary key |
| dog            | boolean       |                       |
| cat            | boolean       |                       |
| exotic         | boolean       |                       |
| instructions   | text          | not null              |
| startDate      | date          | not null              |
| endDate        | date          | not null              |
| sitterId       | int           | not null, foreign key |
| created_at     | datetime      | not null              |
| updated_at     | datetime      | not null              |

## Review

| Column name    | Data Type     | Details               |
|----------------|---------------|-----------------------|
| id             | int           | not null, primary key |
| review         | text          | not null              |
| rating         | int           |                       |
| userId         | int           | not null, foreign key |
| sitterId       | int           | not null, foreign key |
| created_at     | datetime      | not null              |
| updated_at     | datetime      | not null              |

***
