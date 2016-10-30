needs...
flask, MySQL-python, virtualenv

#### https://www.python.org/  파이썬 접속하여 다운받기 
![1.png](http://layer7.kr/zzang/1.png)
#### cmd 창 켜기
#### 명령어 입력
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
#### d_con 다운로드
![2.png](http://layer7.kr/zzang/2.png)

#### cmd 로 (다운받은경로)/d_con/flask_server 폴더 이동
#### 검색 서버 및 채팅 서버 실행(cmd창 두개로)
```
python server.py
python chat.py
```





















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