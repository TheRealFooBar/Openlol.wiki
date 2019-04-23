# Style Guide
In order to keep source code readable, a global style guide is in place. This means that all code must adhere to the style guide.

## Use singular names
Table and property names are to be written in singular form.

**Correct:**
* `User`
* `Comment`
* `CommentVote`

**Incorrect:**
* `Users`
* `Comments`
* `CommentVotes`

*Why is this done?* ORM maps Tables 1:1 to class names, and class names are typically defined in a singular fashion.

## Use Pascal Casing
Table and property names are to be written in Pascal Casing, not camelCase. This means that the first letter, as well as the first letter of every subsequent "word" is capitalized. Words are not seperated by spaces, dashes, underscored or similar.

**Correct:**
* `PostComment`
* `User`
* `RolePermission`

**Incorrect:**
* `postComment`
* `Post_Comment`
* `post-Comment`
* `xXx_p0S+-69-c0Mm3nT_420_xXx`

*Why is this done?* In all honesty, because ALL UPPERCASE SQL SYNTAX is just ugly beyond any doubt. Pascal Case is the only true way.

# Tables
## User

| Column | Type | Constraints | Comment |
|--------|------|-------------|---------|
| ID     | Integer | Primary Key, Autoincrement | |
| DisplayName | Text | Unique, Not Null | |
| Role | Integer | Not Null, References Role(ID) | Admin, Moderator, User, etc. |
| Avatar | Text | | Path to the avatar of the user. If `null`, use a default |
| Email | Text | Not Null, Unique | |
| Password | Text | Not Null | Argon2id Hash |
| PasswordAlgorithm | Integer | Not Null | Increments whenever parameters for Argon2id or any other Key Derivation Function are changed |

## Role

| Column | Type | Constraints | Comment |
|--------|------|-------------|---------|
| ID | Integer | Primary Key, Autoincrement | |
| SystemName | Text | Not Null, Unique | Could be a PK too. I don't know |
| DisplayName | Text | Not Null | Displayable name of the role |

## Permission

| Column | Type | Constraints | Comment |
|--------|------|-------------|---------|
| ID | Integer | Primary Key, Autoincrement | |
| SystemName | Text | Not Null, Unique | This should be a "safe" string, such as `CreatePost`. |
| DisplayName | Text | Not Null | This should be a human-readable text, such as 'Can create new posts' |
| DisplayDescription | Text | | This should be a human-readable description of the permission, such as "This permission enables a user to create new posts" |

## RolePermission

| Column | Type | Constraints | Comment |
|--------|------|-------------|---------|
| Permission | Integer | Not Null, References Permission(ID) | |
| Role | Integer | Not Null, References Role(ID) |
| | | Primary Key (Permission, Role) | Split Primary Key, ensures that the map between permissions and roles includes no duplicates |

## Post

| Column | Type | Constraints | Comment |
|--------|------|-------------|---------|
| ID | Integer | Primary Key, Autoincrement | |
| Title | Text | Not Null | |
| Creator | Integer | Not Null, References User(ID) | |
| Image | Text | Not Null, Unique | Path to the image file |
| CreationTimestamp | Integer | Not Null | Unix-Timestamp of the creation date |

## Comment

| Column | Type | Constraints | Comment |
|--------|------|-------------|---------|
| ID | Integer | Primary Key, Autoincrement | |
| Post | Integer | Not Null, References Post(ID) | |
| Creator | Integer | Not Null, References User(ID) | |
| ReplyTo | Integer | References Comment(ID) | Make sure that the Post(ID) of this comment is the same as the one this comment is replying to |
| Image | Text | | Path to the image of the comment, Optional |
| CreationTimestamp | Integer | Not Null | Unix Timestamp of when the comment was created |

## PostVote

| Column | Type | Constraints | Comment |
|--------|------|-------------|---------|
| Post | Integer | Not Null, References Post(ID) | |
| User | Integer | Not Null, References User(ID) | |
| Type | Integer | Not Null, Check (Type = `1` Or Type = `-1` ) |
| | | Primary Key (Post, User) | A user can only vote once for every post |

## CommentVote

| Column | Type | Constraints | Comment |
|--------|------|-------------|---------|
| Comment | Integer | Not Null, References Comment(ID) | |
| User | Integer | Not Null, References User(ID) | |
| Type | Integer | Not Null, Check (Type = `1` Or Type = `-1` ) |
| | | Primary Key (Comment, User) | A user can only vote once for every comment |