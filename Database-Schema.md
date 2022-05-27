![Screenshot (64)](https://user-images.githubusercontent.com/73143747/170741358-abe220fb-eb11-4e11-b546-e42ff71a7037.png)

##  `users`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| username | string | not null |
| email | email | not null, unique |
| hashedPassword | string | not null, BINARY |
| createdAt | date | not null |
| updatedAt | date | not null |

## `spots`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| userId | integer | not null, foreign key |
| address | varchar | 
| city | varchar | not null |
| state | varchar | not null |
| name | varchar | not null |
| tuition | int | not null |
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
| spotId | integer | not null, foreign key |
| date | datetime | not null |
| startTime | datetime | not null |
| endTime | datetime | not null |
| createdAt | date | not null |
| updatedAt | date | not null |

* `userId` references `Users` table
* `spotId` references `Spots` table


## `reviews`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| spotId | integer | not null, foreign key |
| userId | integer | not null, foreign key |
| review | varchar | not null |
| rating | integer | not null |
| createdAt | date | not null |
| updatedAt | date | not null |


* `userId` references `Users` table
* `spotId` references `Spots` table

## `images`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| spotId | integer | not null, foreign key |
| url | varchar | not null |
| createdAt | date | not null |
| updatedAt | date | not null |

* `spotId` references `Spots` table
