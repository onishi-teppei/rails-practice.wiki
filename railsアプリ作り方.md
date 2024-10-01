## Dockerの起動停止
### イメージ更新
```
> docker compose up --build --no-start
```

### コンテナ起動
```
> docker compose start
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

### 既存のテーブルに外部キー項目のカラムを追加したい
↓のようにコマンドを実行しmigrationファイルを作成
```
docker compose exec app bin/rails g migration AddReferencePaymentMethodIDToOrders
```

changeメソッドでカラムの追加を行う、また`add_reference`で追加したいクラスの外部キーの追加をする。
```
class AddReferencePaymentMethodIdToOrders < ActiveRecord::Migration[7.0]
  def change
    add_reference :orders, :payment_method, foreign_key: { on_update: :restrict, on_delete: :restrict }, comment: '支払い情報'
  end
end
```
https://github.com/onishi-teppei/rails-practice/pull/10/commits/e63e32be6bce91ec567ecd8c51f6065b03958378#diff-6f0d4fcd579d5f4dfbb00199a551c35b301e03dee2af55902857a64fe7885e71R1-R5

migrationを実施してDBを作成
```
docker compose exec app bin/rails db:migrate 
```

子テーブルのmodelに親テーブルへの関連付けを↓のように記載する
```
class Order < ApplicationRecord
  belongs_to :payment_method
```

※親テーブルから呼び出すことがある場合は、`has_many`で親テーブルの方のmodelにも記載が必要

https://github.com/onishi-teppei/rails-practice/pull/10/commits/e63e32be6bce91ec567ecd8c51f6065b03958378#diff-26bbec4be8ce33f60fa824e2bd29e6902e57541818578634bea06bce180b620eR4


## モデルの作成
app/models配下に[テーブル名.rb]を作成して、アプリがDBとのやり取りをする

## ルーティングの見方
現在設定されているルーティングの見方
```
docker compose exec app bin/rails routes
```

ルーティングの参考： https://github.com/onishi-teppei/rails-practice/blob/main/config/routes.rb

## コントローラーの作成
[モデル名]_controller.rbというファイルを app/controller　配下に配置。
routingに沿った関数を定義してviewに渡している
コントローラーの参考: https://github.com/onishi-teppei/rails-practice/blob/main/app/controllers/orders_controller.rb

## viewの作成
以下の名前のファイルを作成
`app/views/[モデル名]/[メソッド名].html.erb`

### データの受け渡し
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

### sessionの使い方
一時的に利用したいがurlに↓のように入れると他の人の情報が見れるときなどに使う、実態はデフォルトではcookieなどと同じような感じでユーザのローカル環境に保存される
　`https://sample/orders/complete?id=123'

↓のような形でsessionを利用して情報を引き出すことができる。
```
@order = Order.find_by(id: session[:order_id])
```
https://github.com/onishi-teppei/rails-practice/blob/682dc3181f23eaaa609423c4a2a37168a5ae5152/app/controllers/orders_controller.rb#L14

ただし、セッションが残り続けてしまって良くないケースもあるのでセッションを利用した後は↓のように削除するのが良さそう
```
session[:order_id] = nil
```
https://github.com/onishi-teppei/rails-practice/blob/682dc3181f23eaaa609423c4a2a37168a5ae5152/app/controllers/orders_controller.rb#L25

## validationの使い方
### シンプルな使い方
オブジェクトがDBに保存される前に、そのデータが正しいかどうかを検証する仕組みのこと

↓のような形でバリデーションをかけることができる
```
  validates :name, presence: true, length: { maximum: 40 }
```
https://github.com/onishi-teppei/rails-practice/blob/fc047973de367719696be3d62977f3ff21495582/app/models/order.rb#L4

バリデーションエラーの場合に以下のようにcontrollerで再度newを表示する
```
return render :new if @order.invalid?
```
https://github.com/onishi-teppei/rails-practice/blob/fc047973de367719696be3d62977f3ff21495582/app/controllers/orders_controller.rb#L9


viewでエラーを表示させる。`app/views/shared/_error_messages.html.erb`にエラーを記述する
```
<%= render partial: 'shared/error_messages', locals: { record: @order, symbol: :name } %>
```
https://github.com/onishi-teppei/rails-practice/blob/fc047973de367719696be3d62977f3ff21495582/app/views/orders/new.html.erb#L9

### validationのテンプレート化

`app/validators/`にvalodationをテンプレート化できる
```
class EmailFormatValidator < ActiveModel::EachValidator
  def validate_each(record, attribute, value)
    return if /\A[\w+\-.]+@[a-z\d\-.]+\.[a-z]+\z/i.match?(value)

    record.errors.add(attribute, 'の形式が正しくありません')
  end
end
```
https://github.com/onishi-teppei/rails-practice/blob/fc047973de367719696be3d62977f3ff21495582/app/validators/email_format_validator.rb#L1

以下のようにテンプレート化したvalidationのclass名をラクダから `_` 繋ぎに変えることで利用できる
```
validates :email, presence: true, length: { maximum: 100 }, email_format: true
```

### コールバックで入力内容変換

↓のようにすることでvalidationの後に入力したフォーマットの変換ができる
```
after_initialize :format_telephone
```

内容はその下にprivateメソッドを定義しておく
```
  private

  def format_telephone
    return if telephone.blank?

    self.telephone = telephone.tr('０-９', '0-9').delete('^0-9')
  end
```
https://github.com/onishi-teppei/rails-practice/blob/fc047973de367719696be3d62977f3ff21495582/app/models/order.rb#L14

## テストコード書き方

### modelのテストコード(単体テスト)

テストファイルの作成は↓のコマンド
```
docker compose exec app bin/rails g rspec:model Order
```

与えたいテストデータを↓のように作成
```
  describe '#valid?' do
    let(:name) { 'サンプルマン' }
    let(:email) { 'test@example.com' }
    let(:telephone) { '09012345678' }
    let(:delivery_address) { '東京都渋谷区亀有公園前1-2-1' }
    let(:params) do
      {
        name:,
        email:,
        telephone:,
        delivery_address:
      }
    end
```
https://github.com/onishi-teppei/rails-practice/pull/9/commits/772e9f29e4f4d5dd4506324afc167ba7f8bdb1ff#diff-303b64d0e6ceba9bd861c3c718b9ed897d5dec8c0bd167fba90959da9c5f622bR4-R16

テストを↓のように定義する
```
    it '返り値が正しいこと' do
      order = Order.new(params)
      expect(order.valid?).to eq true
    end
```

https://github.com/onishi-teppei/rails-practice/pull/9/commits/cf11f9678df6aad51e6aea17db72abdfa68cbca6#diff-303b64d0e6ceba9bd861c3c718b9ed897d5dec8c0bd167fba90959da9c5f622bR18-R21


短縮した形として↓のように書くこともできる
```
subject { Order.new(params).valid? }
```

https://github.com/onishi-teppei/rails-practice/pull/9/commits/772e9f29e4f4d5dd4506324afc167ba7f8bdb1ff#diff-303b64d0e6ceba9bd861c3c718b9ed897d5dec8c0bd167fba90959da9c5f622bR18

与えたテストデータを上書きしてテストしたい場合は↓のように実施
```
    context '名前が空白の場合' do
      let(:name) { '' }

      it { is_expected.to eq false }
    end
```
https://github.com/onishi-teppei/rails-practice/pull/9/commits/772e9f29e4f4d5dd4506324afc167ba7f8bdb1ff#diff-303b64d0e6ceba9bd861c3c718b9ed897d5dec8c0bd167fba90959da9c5f622bR22-R26

テストの実行コマンドは↓
```
docker compose exec app bundle exec rspec
```

### システムテスト(結合テスト)

テストファイルの作成は↓のコマンド
```
docker compose exec app bin/rails g rspec:system Orders
```

テストデータを与える方法は↓でmodelと同じ
```
RSpec.describe "Orders", type: :system do
  let(:name) { 'サンプルマン' }
  let(:email) { 'test@example.com' }
  let(:telephone) { '0312345678' }
  let(:delivery_address) { '東京都新宿区亀有公園前' }
```
https://github.com/onishi-teppei/rails-practice/pull/9/commits/5e7c5deceecf3762d8d0dc15df18902ef721ab2a#diff-10ebb6810cd55059f53e2a1ea3c66e1834868d81f6c9953cb890ecaa135084e7R3-R7

テストを↓のように定義して、実際にページに遷移した際にどういう行動をしてどうなったかといったことを記載している。
```
  it '商品を注文できること' do
    visit new_order_path

    fill_in 'お名前', with: name
    fill_in 'メールアドレス', with: email
    fill_in '電話番号', with: telephone
    fill_in 'お届け先住所', with: delivery_address

    click_on '確認画面へ'

    expect(current_path).to eq confirm_orders_path

    click_on 'OK'

    expect(current_path).to eq complete_orders_path
    expect(page).to have_content "#{name}様"

    # 完了ページを再訪すると、トップページへ戻る
    visit complete_orders_path
    expect(current_path).to eq new_order_path

    order = Order.last
    expect(order.name).to eq name
    expect(order.email).to eq email
    expect(order.telephone).to eq telephone
    expect(order.delivery_address).to eq delivery_address
  end
```

https://github.com/onishi-teppei/rails-practice/pull/9/commits/5e7c5deceecf3762d8d0dc15df18902ef721ab2a#diff-10ebb6810cd55059f53e2a1ea3c66e1834868d81f6c9953cb890ecaa135084e7R9-R35


テストデータを上書きしたい場合は↓のようにする
```
  context '入力情報に不備がある場合' do
    it '確認画面へ遷移することができない' do
      visit new_order_path

      fill_in 'お名前', with: name
      fill_in 'メールアドレス', with: email
      fill_in '電話番号', with: '090123456789'
      fill_in 'お届け先住所', with: delivery_address

      click_on '確認画面へ'

      expect(current_path).to eq confirm_orders_path
      expect(page).to have_content '電話番号は11文字以内で入力してください'
    end
  end
```
https://github.com/onishi-teppei/rails-practice/pull/9/commits/5e7c5deceecf3762d8d0dc15df18902ef721ab2a#diff-10ebb6810cd55059f53e2a1ea3c66e1834868d81f6c9953cb890ecaa135084e7R37-R51

テストの実行は↓のコマンドでファイル指定して実施できる
```
docker compose exec app bundle exec rspec spec/system/orders_spec.rb
```