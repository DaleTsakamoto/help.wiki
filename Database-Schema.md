## Users table (Helper/Helpee)

| **column name**  | **data type** | **details**           |
| ---------------- | ------------- | --------------------- |
| `id`             | integer       | not null, primary key |
| `username`       | string(50)    | not null              |
| `email`          | string(50)    | not null, unique      |
| `helpType`       | boolean       | not null              |
| `hashedPassword` | binary string | not null              |
| `avatar`         | string(255)   |                       |
| `bio`            | text          |                       |
| `createdAt`      | datetime      | not null              |
| `updatedAt`      | datetime      | not null              |

- unique index on `username`
- unique index on `email`
- Sequelize `hasMany` `Tasks` association
- Sequelize `hasMany` `HelpingHands` association
- Sequelize `hasMany` `Testimony` association
- Sequelize `belongsToMany` `Users` associations through `HelpingHands`; NOTE: `foreignKey` should point to the `id` of the perspective of the `User` _being examined for the relationship_, so 
  ```
  Users.belongsToMany(models.Users, {through: HelpingHands, as: "helperId", foreignKey: "helpeeId", otherKey: "helperId"});
  Users.belongsToMany(models.Users, {through: HelpingHands, as: "helpeeId", foreignKey: "helperId", otherKey: "helpeeId"});
  Users.belongsToMany(models.Users, {through: Tasks, as: "helperId", foreignKey: "helpeeId", otherKey: "helperId"});
  Users.belongsToMany(models.Users, {through: Tasks, as: "helpeeId", foreignKey: "helperId", otherKey: "helpeeId"});
  Users.belongsToMany(models.Users, {through: Testimonies, as: "helperId", foreignKey: "helpeeId", otherKey: "helperId"});
  Users.belongsToMany(models.Users, {through: Testimonies, as: "helpeeId", foreignKey: "helperId", otherKey: "helpeeId"});
  ```

## Tasks
| **column name**  | **data type** | **details**           |
| ---------------- | ------------- | --------------------- |
| `id`             | integer       | not null, primary key |
| `category`       | string(50)    | not null              |
| `details`        | text          |                       |
| `mapUrl`         | string(255)   |                       |
| `helperId`       | integer       | not null, foreign key |
| `helpeeId`       | integer       | not null, foreign key |
| `createdAt`      | datetime      | not null              |
| `updatedAt`      | datetime      | not null              |

- `helperId` references `Users` table
- `helpeeId` references `Users` table
-  Sequelize `belongsTo` `Users` association


## Testimonies table (Review)

| **column name** | **data type** | **details**           |
| --------------- | ------------- | --------------------- |
| `id`            | integer       | not null, primary key |
| `comment`       | string(255)   | not null              |
| `helperId`      | integer       | not null, foreign key |
| `helpeeId`      | integer       | not null, foreign key |
| `createdAt`     | datetime      | not null              |
| `updatedAt`     | datetime      | not null              |

- `helperId` references `Users` table
- `helperId` references `Users` table
- Sequelize `belongsTo` `Users` association


## HelpingHands table (ratings)

| **column name** | **data type** | **details**           |
| --------------- | ------------- | --------------------- |
| `id`            | integer       | not null, primary key |
| `hands`         | integer(1, 5) | not null              |
| `helperId`      | integer       | not null, foreign key |
| `helpeeId`      | integer       | not null, foreign key |
| `createdAt`     | datetime      | not null              |
| `updatedAt`     | datetime      | not null              |

- `helperId` references `Users` table
- `helperId` references `Users` table
- Sequelize `belongsTo` `Users` association
