## Users table

| **column name**  | **data type** | **details**           |
| ---------------- | ------------- | --------------------- |
| `id`             | integer       | not null, primary key |
| `username`       | string(50)    | not null, unique      |
| `email`          | string(50)    | not null, unique      |
| `hashedPassword` | binary string | not null              |
| `avatar`         | string(255)   |                       |
| `description`    | string(255)   |                       |
| `createdAt`      | datetime      | not null              |
| `updatedAt`      | datetime      | not null              |

- both `avatar` and `description` are designed for future expansion of the user profile to set their own picture and brief "about"
- unique index on `username`
- unique index on `email`
- Sequelize `hasMany` `Stories` association
- Sequelize `hasMany` `Likes` association
- Sequelize `hasMany` `Comments` association
- Sequelize `belongsToMany` `Users` associations through `Followers`; NOTE: `foreignKey` should point to the `id` of the perspective of the `User` _being examined for the relationship_, so 

   1\. for _following_ someone else, "I" (my `id`) is the `foreignKey` and in that relation is in the `followerId` position on the `Followers` table, while who I am following is the `otherKey` set to that other user's `userId`, then

   2\. for who is a _follower_ of "me" (my `id`), again, is the `foreignKey` and in that relation is in the `userId` position on the `Followers` table, while who is my follower is the `otherKey` and has their `id` in the `followerId` position of the table. Here is the example layout of that relation:
  ```
  Users.belongsToMany(models.Users, {through: Followers, as: "following", foreignKey: "followerId", otherKey: "userId"});
  Users.belongsToMany(models.Users, {through: Followers, as: "followers", foreignKey: "userId", otherKey: "followerId"});
  ```


## Stories table

| **column name**  | **data type** | **details**           |
| ---------------- | ------------- | --------------------- |
| `id`             | integer       | not null, primary key |
| `draft`          | text          |(null after published) |
| `published`      | text          |(null until published) |
| `title`          | string(100)   | not null              |
| `subtitle`       | string(100)   |                       |
| `imageLink`      | string(255)   |                       |
| `userId`         | integer       | not null, foreign key |
| `publishAfter`   | datetime      |                       |
| `createdAt`      | datetime      | not null              |
| `updatedAt`      | datetime      | not null              |

- `publishAfter` is reserved for future expansion to set a date/time for a story to publish in the future
- `userId` references `Users` table
- Sequelize `belongsTo` `Users` association
- Sequelize `hasMany` `Likes` association
- Sequelize `hasMany` `Comments` association

## Story Comments table 

| **column name** | **data type** | **details**           |
| --------------- | ------------- | --------------------- |
| `id`            | integer       | not null, primary key |
| `comment`       | string(255)   | not null              |
| `storyId`       | integer       | not null, foreign key |
| `userId`        | integer       | not null, foreign key |
| `createdAt`     | datetime      | not null              |
| `updatedAt`     | datetime      | not null              |

- `userId` references `Users` table
- `storyId` references `Stories` table
- Sequelize `belongsTo` `Users` association
- Sequelize `belongsTo` `Stories` association

## Story Likes table

| **column name** | **data type** | **details**           |
| --------------- | ------------- | --------------------- |
| `id`            | integer       | not null, primary key |
| `likesCount`    | integer       | min=0, max=50         |
| `storyId`       | integer       | not null, foreign key |
| `userId`        | integer       | not null, foreign key |
| `createdAt`     | datetime      | not null              |
| `updatedAt`     | datetime      | not null              |

- `userId` references `Users` table
- `storyId` references `Stories` table
- Sequelize `belongsTo` `Stories` association
- Sequelize `belongsTo` `Users` association

## Followers table

| **column name** | **data type** | **details**           |
| --------------- | ------------- | --------------------- |
| `id`            | integer       | not null, primary key |
| `userId`        | integer       | not null, foreign key |
| `followerId`    | integer       | not null, foreign key |
| `createdAt`     | datetime      | not null              |
| `updatedAt`     | datetime      | not null              |

- `userId` references `Users` table
- `followerId` references `Users` table
- Sequelize: As a join table, this actually has no associations itself, but uses associations for the table(s) involved (so in this case Users only, see code posted in users)
