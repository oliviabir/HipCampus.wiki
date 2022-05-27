![Screenshot (68)](https://user-images.githubusercontent.com/73143747/170797295-ed9f98d5-37e8-4e67-8d6c-e6ba202b64b3.png)



##  `users`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| username | string | not null |
| email | email | not null, unique |
| hashedPassword | string | not null, BINARY |
| createdAt | date | not null |
| updatedAt | date | not null |

## `campuses`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| userId | integer | not null, foreign key |
| name | varchar | not null | 
| city | varchar | not null |
| state | varchar | not null |
| description | text | not null |
| tuition | int | not null |
| inStateTuition | int |
| public | boolean | defaultValue: false |
| private | boolean | defaultValue: false |
| createdAt | date | not null |
| updatedAt | date | not null |

* `userId` references `Users` table


## `bookings`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| userId | integer | not null, foreign key |
| campusId | integer | not null, foreign key |
| date | datetime | not null |
| startTime | datetime | not null |
| endTime | datetime | not null |
| createdAt | date | not null |
| updatedAt | date | not null |

* `userId` references `Users` table
* `campusId` references `Campuses` table


## `reviews`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| campusId | integer | not null, foreign key |
| userId | integer | not null, foreign key |
| review | varchar | not null |
| rating | integer | not null |
| createdAt | date | not null |
| updatedAt | date | not null |


* `userId` references `Users` table
* `campusId` references `Campuses` table

## `images`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| campusId | integer | not null, foreign key |
| url | varchar | not null |
| createdAt | date | not null |
| updatedAt | date | not null |

* `campusId` references `Campuses` table

## `favorites`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| userId | integer | not null, foreign key |
| campusId | integer | not null, foreign key |

* `userId` references `Users` table
* `campusId` references `Campuses` table