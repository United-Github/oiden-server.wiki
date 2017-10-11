# DB Structure
``` sql
-- User
CREATE TABLE user
(id                INT UNSIGNED AUTO_INCREMENT COMMENT 'id',
 username          VARCHAR(100) NOT NULL     COMMENT '名前',
 password          VARCHAR(255) NOT NULL     COMMENT 'パスワード',
 icon              VARCHAR(300) DEFAULT NULL COMMENT 'アイコン',
 created           DATETIME     DEFAULT NULL COMMENT '作成日',
PRIMARY KEY (id)) COMMENT = 'ユーザ';

-- UserLocation 使うか微妙
CREATE TABLE user_location
(id                INT UNSIGNED AUTO_INCREMENT COMMENT 'id',
 user_id           INT      NOT     NULL COMMENT 'ユーザID',
 device_tag        VARCHAR(300) DEFAULT NULL COMMENT 'デバイスのタグ',
 created           DATETIME DEFAULT NULL COMMENT '更新日',
PRIMARY KEY (id)) COMMENT = 'ユーザのデバイス情報';


-- koko
CREATE TABLE koko
(id       INT UNSIGNED AUTO_INCREMENT COMMENT 'id',
 user_id           INT      NOT     NULL COMMENT 'ユーザID',
 location-lati     decimal  NOT     NULL COMMENT '緯度', -- INTじゃないよ
 location-longi    decimal  NOT     NULL COMMENT '経度',
 content           TEXT     NOT     NULL COMMENT '本文',
 like              INT      DEFAULT 0    COMMENT 'いいね',
 section           VARCHAR(6)   NOT NULL COMMENT 'セクション',
 modified          INT      DEFAULT NULL COMMENT '親',
 created           DATETIME DEFAULT NULL COMMENT '作成日',
 PRIMARY KEY (id)) COMMENT = 'ココ';

 -- koko attach
 CREATE TABLE koko_attach
(id       INT UNSIGNED AUTO_INCREMENT COMMENT 'id',
 koko_id           INT          NOT     NULL COMMENT 'ココID',
 name              VARCHAR(100) NOT NULL COMMENT 'ハッシュ名',
 origin_name       VARCHAR(100) NOT NULL COMMENT 'オリジナル名',
 type              VARCHAR(5)   NOT NULL COMMENT 'タイプ',
 created           DATETIME DEFAULT NULL COMMENT '作成日',
 PRIMARY KEY (id)) COMMENT = 'ココ添付';
```


