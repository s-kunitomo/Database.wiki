# DDL(Data Definition Language)
1. CREATE 
1.1 データベース 
``` 
create database python; 
```
``` 
create database python default character set utf8; 
```

1.2 テーブル 
* 基本 
``` 
create table pritest
(
    id int,
    name varchar(10)
); 
```

* 制約条件を指定
```
create table pritest
(
    id int not null primary key,
    name varchar(10)
);

create table pritest
(
    id int,
    name varchar(10),
    constraint id primary key
    (
    	id
    )
) engine = InnoDB;
```

* エンジンの指定
```
create table pritest
(
    id int not null primary key,
    name varchar(10)
) engine = InnoDB;
```
2. ALTER
* カラムの名前変更
``` 
alter table pritest change id no int not null; 
```

* カラムの追加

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

1. ドメインのみ変更(modify)
```
alter table pritest modify id bigint;
```

2. ドメイン／名前を変更(change)
```
alter table pritest change id no biging not null;
```

## 制約
1. 主キー
* create文 
```
create table pritest
(
    id int primary key,
    name varchar(10)
); 
```

* alter文
``` 
alter table pritest add
constraint KEY_NAME primary key
(
    id
);
```

2. 外部キー
* create文 
```
create table pritest
(
    id int primary key,
    name varchar(10)
); 
```

* alter文
``` 
alter table pritest
```

3. NOT NULL
* create文 
```
create table pritest
(
    id int primary key,
    name varchar(10)
); 
```

* alter文
``` 
alter table pritest
```

4. UNIQUE
* create文 
```
create table pritest
(
    id int primary key,
    name varchar(10)
); 
```

* alter文
``` 
alter table pritest
```

5. check制約


## インデックス


## 統計情報


## データ 
### INSERT 
```
insert into pritest()
```


## 参考サイト
* [w3c school](http://www.w3schools.com/sql/default.asp)

# ストアドプロシジャ
## 作成
```
```

## 更新
```
```

## 削除
```
```

## 参考サイト
* [ストアドプロシージャの基本的ななにか](http://qiita.com/setsuna82001/items/e742338eb93e3a48ba46)
