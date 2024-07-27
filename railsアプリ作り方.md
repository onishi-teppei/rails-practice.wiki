## Dockerの起動停止
### イメージ更新
```
> docker compose up --build --no-start
```

### コンテナ起動
```
> > docker compose start
```

### 停止
```
> docker compose stop
```

### 削除
```
> docker compose down -v
```

### 現在の状態確認
```
> docker ps
```

## migration
### migrationファイルを作成
- docker compose exec [コンテナ名]
  - どのコンテナを指定してコマンドを実行するか指定
- bin/rails
  - Rails実行ファイル
  - rails4まではrake、それ以降はbin/railsの使用が推奨

```
> docker compose exec [コンテナ名] bin/rails g migration [ファイル名] [追加カラム]
```


```
> docker compose exec app bin/rails g migration CreateOders name:string
      invoke  active_record
      create    db/migrate/20240721050133_create_oders.rb
```

### マイグレーションの実施
```
> docker compose exec [コンテナ名] bin/rails db:migrate
```

```
> docker compose exec app bin/rails db:migrate
== 20240721050133 CreateOrders: migrating =====================================
-- create_table(:orders, {:comment=>"注文情報"})
   -> 0.0028s
== 20240721050133 CreateOrders: migrated (0.0028s) ============================
```

### マイグレーションの取り消し
1つ前にmigrationした内容を取り消してくれる
```
> docker compose exec app bin/rails db:rollback
```

```
> docker compose exec app bin/rails db:rollback
== 20240721050133 CreateOrders: reverting =====================================
-- drop_table(:orders, {:comment=>"注文情報"})
   -> 0.0016s
== 20240721050133 CreateOrders: reverted (0.0064s) ============================
```

### モデルの作成
app/models配下に[テーブル名.rb]を作成して、アプリがDBとのやり取りをする

### ルーティングの見方
現在設定されているルーティングの見方
```
docker compose exec app bin/rails routes
```

ルーティングの参考： https://github.com/onishi-teppei/rails-practice/blob/main/config/routes.rb

### コントローラーの作成
[モデル名]_controller.rbというファイルを app/controller　配下に配置。
routingに沿った関数を定義してviewに渡している
コントローラーの参考: https://github.com/onishi-teppei/rails-practice/blob/main/app/controllers/orders_controller.rb

### viewの作成
以下の名前のファイルを作成
`app/views/[モデル名]/[メソッド名].html.erb`

#### データの受け渡し
以下のような形でインスタンス変数を利用して次のメソッドにリクエストを投げる
```
  <%= form_for @order, url: confirm_orders_path do |f| %>
  <% end %>
```

pathを確認するには以下のように調べて`[調べた名前]_path`で作成。


```
%docker compose exec app bin/rails routes | grep orders                                                     [3.3.0]
WARN[0000] /Users/oonishiteppei/practice/rails-practice/docker-compose.yml: `version` is obsolete 
                          confirm_orders POST   /orders/confirm(.:format)                                                                         orders#confirm
                                  orders POST   /orders(.:format)                                                                                 orders#create
                               new_order GET    /orders/new(.:format)                                                                             orders#new
```

### 日本語名の定義
`config/locales/ja.yml`を作成して以下のように記載、これによってnameがお名前と表示される
```
ja:
  activerecord:
    attributes:
      order:
        name: お名前
```
参考： https://github.com/onishi-teppei/rails-practice/blob/main/config/locales/ja.yml


日本語の辞書名の呼び出し
以下のような形で呼び出せる
```
<%= t('activerecord.attributes.order.name') %>
```