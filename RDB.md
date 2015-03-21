# DDL(Data Definition Language)
1. CREATE
* データベース 
``` 
create database python; 
```
``` 
create database python default character set utf8; 
```

* テーブル 
基本 
``` 
create table pritest
(
    id int,
    name varchar(10)
); 
```

制約条件を指定
```
create table pritest
(
    id int not null primary key,
    name varchar(10)
);
```

2. ALTER
* テーブル 
``` 
create table goods
(
id int, name varchar(20), price int
); 
```

3. DROP
* テーブル
``` 
drop table pritest
```

## ドメイン
* int / integer    4 バイト整数
* smailint         2 バイト整数
* bigint / int8    8 バイト整数
* float            浮動小数点
* double / real    倍精度浮動小数点
* date             日付
* time             時間
* timestamp        日付時間
* char(文字数)     固定長文字列  (最大 256 文字)
* varchar(文字数)  可変長文字列  (最大 256 文字)
* text             ラージ文字列  (最大 65535 文字)
* mediumtext       ラージ文字列  (最大 16777215 文字)
* largetext        ラージ文字列  (最大 4294967295 文字)
* blob             ラージバイナリ(最大 65535 bytes)
* mediumblob       ラージバイナリ(最大 16777215 bytes)
* largeblob        ラージバイナリ(最大 4294967295 bytes)

## 制約
1. 主キー
* create文 
```
create table pritest
(
    id int **primary key**,
    name varchar(10)
); 
```

2. 外部キー

3. NOT NULL

4. UNIQUE

## インデックス


## 統計情報
