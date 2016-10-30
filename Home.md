needs...
flask, MySQL-python, virtualenv

1. https://www.python.org/  파이썬 접속하여 다운받기 
![1.png](http://layer7.kr/zzang/1.png)
2. cmd 창 켜기
3. 명령어 입력
```
pip3 install flask
pip3 install MySQL-python
pip3 install virtualenv
```
==> 안되는거 있으면
```
easy_install flask
easy_install MySQL-python
easy_install virtualenv
```
4. 























###개발자용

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