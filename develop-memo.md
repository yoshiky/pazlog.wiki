メモ

* 降臨ダンジョン名の日本語ソートがorderメソッドだけでは正しく動かないので（PostgreSQLの照合順序がen_US.UTF-8であるため）、以下のSQLをherokuコマンドラインで実施。

```
$heroku pg:psql

> ALTER TABLE dungeons ALTER COLUMN name COLLATE TYPE VARCHAR COLLATE "ja_JP.utf8";
```