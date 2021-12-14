![Database Schema](https://media.discordapp.net/attachments/920353352490049596/920353636213723197/unknown.png?width=598&height=686)


## Users Table
| column name | data type | details |
| ----------- | --------- | ------- |
| id | int | not null, primary key |
| firstName | string | not null |
| lastName | string | not null |
| email | string | not null, unique |
| workplace | string | |
| city | string | |
| state | string | |
| birthCity | string | |
| birthState | string | |
| profileImageUrl | string | |
| backgroundImageUrl | string | |
| hashedPassword | string.binary | not null |
| createdAt | timestamp | |
| updatedAt | timestamp| |

## Posts Table
| column name | data type | details |
| ----------- | --------- | ------- |
| id | int | not null, primary key|
| userId | int | not null, foreign key |
| content | text | |
| imageUrl | string | |
| createdAt | timestamp | |
| updatedAt | timestamp| |

`userId` references the `Users` table.

## Comments Table
| column name | data type | details |
| ----------- | --------- | ------- |
| id | int | not null, primary key|
| userId | int | not null, foreign key|
| postId | int | not null, foreign key|
| content | text | not null |
| createdAt | timestamp | |
| updatedAt | timestamp| |

`userId` references the `Users` table, `postId` references the `Posts` table.

## Friends Table
| column name | data type | details |
| ----------- | --------- | ------- |
| id | int | not null, primary key|
| sessionUserId | int | not null, foreign key |
| friendId | int | not null, foreign key |
| createdAt | timestamp | |
| updatedAt | timestamp| |

`sessionUserId` references the `Users` table, `friendId` references the `Users` table.

## FriendRequests Table
| column name | data type | details |
| ----------- | --------- | ------- |
| id | int | not null, primary key|
| sessionUserId | int | not null |
| friendId | int | not null |
| createdAt | timestamp | |
| updatedAt | timestamp| |

`sessionUserId` references the `Users` table, `friendId` references the `Users` table.