We created a free database hosted by ClearDB where so that we can start to create tables for our website. We need to store applications, comments, notifications, posts, profiles, saves, and users. The connection information has been shared with the group.

This week, we will be cleaning up our HTML code to ensure it passes validation and uses semantic tags where possible.

We will also need to create a change password form and add an update location button on the home page

Password storing - Figure out how to hash with salt

## SQL Queries to create tables:
`CREATE TABLE Users(`
	
 `user_id INTEGER AUTO_INCREMENT,`
 `username VARCHAR(45) NOT NULL,`
 `pwd VARCHAR(100) NOT NULL,`
 `firstName VARCHAR(45) NOT NULL,`
 `lastName VARCHAR(45) NOT NULL,`
 `email VARCHAR(45) NOT NULL,`
 `phoneNumber INTEGER,`
 `birthday DATE NOT NULL,`
 `inactive bit NOT NULL,`
 `PRIMARY KEY(user_id)`
 `); `

 `CREATE TABLE Profiles(`
	
 `user_id INTEGER,`
 `quals_degrees VARCHAR(45),`
 `areaOfStudy VARCHAR(45),`
 `yearsOfStudy VARCHAR(45),`
 `secondaryAreaOfStudy VARCHAR(45),`
 `about VARCHAR(300),`
 `achievements_interests VARCHAR(300),`
 `PRIMARY KEY(user_id),`
 `FOREIGN KEY(user_id) REFERENCES users(user_id)`
 `);`

`CREATE TABLE posts (`
    `post_id int AUTO_INCREMENT,`
    `creationDate Date NOT NULL,`
    `author_id int NOT NULL,`
    `title varchar(50) NOT NULL,`
    `content varchar(2000) NOT NULL,`
    `reports int NOT NULL DEFAULT 0,`
    `inactive bit NOT NULL DEFAULT 0,`
    `PRIMARY KEY (post_id),`
    `FOREIGN KEY (author_id) REFERENCES users(user_id)`
`);`

`CREATE TABLE applications (`
    `user_id int,`
    `post_id int,`
    `status int NOT NULL,`
    `PRIMARY KEY (user_id, post_id),`
    `FOREIGN KEY (user_id) REFERENCES users(user_id),`
    `FOREIGN KEY (post_id) REFERENCES posts(post_id)`
`);`

`CREATE TABLE saves (`
    `user_id int,`
    `post_id int,`
    `status int NOT NULL,`
    `PRIMARY KEY (user_id, post_id),`
    `FOREIGN KEY (user_id) REFERENCES users(user_id),`
    `FOREIGN KEY (post_id) REFERENCES posts(post_id)`
`);`

`CREATE TABLE comments (`
    `comment_id int AUTO_INCREMENT,`
    `post_id int NOT NULL,`
    `author_id int NOT NULL,`
    `creationDate Date NOT NULL,`
    `parent_id int,`
    `content varchar(500) NOT NULL,`
    `reports int NOT NULL DEFAULT 0,`
    `inactive bit NOT NULL DEFAULT 0,`
    `PRIMARY KEY (comment_id),`
    `FOREIGN KEY (post_id) REFERENCES posts(post_id),`
    `FOREIGN KEY (author_id) REFERENCES users(user_id),`
    `FOREIGN KEY (parent_id) REFERENCES comments(comment_id)`
`)`

`CREATE TABLE notifications (`
    `notification_id int AUTO_INCREMENT,`
    `kind int NOT NULL,`
    `user_id int NOT NULL,`
    `post_id int,`
    `comment_id int,`
    `inactive bit NOT NULL DEFAULT 0,`
    `PRIMARY KEY (notification_id),`
    `FOREIGN KEY (user_id) REFERENCES users(user_id),`
    `FOREIGN KEY (post_id) REFERENCES posts(post_id),`
    `FOREIGN KEY (comment_id) REFERENCES comments(comment_id)`
`)`



