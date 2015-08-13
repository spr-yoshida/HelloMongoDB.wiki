Welcome to the HelloMongoDB wiki!
## MongoDBを使う
##### インストール
`$ brew update`  
`$ brew install mongodb`  
デフォルト設定のディレクトリ作成  
`$ mkdir -p /data/db`  
adminグループに変更  
`$ chown -R :admin /data/`  
adminグループに書き込み権限付与  
`$ chmod g+w db`  

##### 起動
`$ mongod`  
##### クライアントでMongoDBを操作  
`$ mongo`  

##### 終了
`> exit`  

##### 全てのデータベースを表示  
`> show dbs`  

##### db変更または作成  
`> use testdb`  

##### db確認
`> db`  

##### コレクションの作成
`> db.createCollection(“people")`  

##### コレクション確認
`> show collections`  

##### コレクションの削除
`> db.people.drop();`  

##### データ登録
`> db.people.insert({“name”:”Bob”,”email”:”sample@test.com”,”age”:”20"});`  

##### データ取得
`> db.people.find();`  

##### データ検索
年齢が20のデータ  
`> db.people.find({“age”:”20”});`  
年齢が20のデータの名前  
`> db.people.find({"age":"20"},{"name":"true","email":"true"});`  
年齢が20以外  
`> db.people.find({"age":{$ne:20}});`  
年齢が20より上  
`> db.people.find({"age":{$gt:20}});`  

##### データ削除
`> db.people.remove();`
