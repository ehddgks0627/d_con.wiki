

needs...
flask, MySQL-python, virtualenv




























###개발자용

Welcome to the d_con wiki!

```SQL
CREATE DATABASE `d_con`;

CREATE TABLE `room_list`(
`key` INTEGER NOT NULL AUTO_INCREMENT,
`name` VARCHAR(128) NOT NULL,
PRIMARY KEY (`key`)
)ENGINE=InnoDB;

#room_name
CREATE TABLE `room_{$key}`(
`message` VARCHAR(4096) NOT NULL,
`nick` VARCHAR(128) NOT NULL
)ENGINE=InnoDB;
```