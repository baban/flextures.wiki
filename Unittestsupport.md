Document is now translating please wait....

# about Unit test support

flextures can call in unit test tools, RSpec, Should
(minitest is not support now)

## RSpec

When you use flextures in RSpec, using like 'fixtures' function
For example, under sample load users.csv and items.csv to database 

```ruby
 describe ItemShopController do
  flextures :users, :items
```

if you want to change fixtures file name.
Hash style format can load another file name.

```ruby
 describe ItemShopController do
  flextures :items, :users => "itmshop/users" # load "itemshop/users.csv"
```

'fixtures :all' load all fixtures data

```ruby
 describe ItemShopController do
  flextures :all
```

flextures function can set option.
below sample set 'unfilter' option.

'unfilter' option forbiddon FactoryFilter

```ruby
 describe ItemShopController do
  flextures( { unfilter: true }, :users )
```

## Shoulda Support

shouldaを利用した場合も呼び出し方は同じでflextures関数にテーブルの名前を指定してやるだけです
ただしcontextの内側に書かないと現在は呼び出しできません

```ruby
class LoadTest < Test::Unit::TestCase
  context "context" do
    flextures :users
```

## その他の関数

fixtures関数以外に、テスト向けに以下の関数が設定されています

 method name                    | description
 -------------------------------|--------------------
 flextures_delete(table_names)  | データを空にしたいテーブルの一覧
 flextures_set_options(options) | オプションの設定をコンテキストごとにまとめて設定します

## オプションについて

現在は以下の様なオプションを引き渡すことができます

 option     | description
 -----------|----------------------------------------------------------------------------------------
 cache      | テーブルに既にデータが入っている場合はそれを利用して再度のロードをしないでテストの実行速度を高速化します
 dir        | fixtureを読み込むディレクトリを指定出来ます
 minus      | ここで指定されたカラムのデータは読み込む前に破棄されて、FactoryFilterやfixturesが保管したものが引き渡されます
 silent     | できるだけエラーメッセージを出力しないようにします
 stair      | [階差ロード機能](階差ロード機能の説明)をONにします
 strict     | データのロード時に値の補完を自動で行わないでエラーをそのままraiseします
 unfilter   | FactoryFilterを適応しないでデータのロードを行います
 controller | "controllers/オプションで与えられたコントローラ名" のディレクトリからデータを探します
 action     | "controllers/コントローラ名/アクション名" のディレクトリからデータを探します
 model      | "models/モデル名" のディレクトリからデータを探します
 method     | "models/モデル名/アクション名" のディレクトリからデータを探します

### cache オプションについて

通常のActiveRecordで用意されているfixture関数はテストの実行速度を上げるために、できるだけ無駄なデータの読み込みをしないように工夫されています
そのため、テストの内部でデータの挿入や更新を行なっても、その値が次のテストに引き継がれるという副作用があります

flexturesの場合はその副作用を起こさないために、基本的にはデータをできるだけ更新するようにしています
そのため逆にデータを読み出すだけで更新や挿入を行わない場合でもテーブルのデータを読みなおすので
テストの実行速度が遅くなるという欠点を抱えていますが
これは気になった頃にデータのロードしか行わないものにcacheオプションを加えていけば解決すると考えています
まとめて指定する場合は

```ruby
flextures_set_options( cache: true )
```
とテストの中に記述すればまとめて指定出来ますので

### ディレクトリ指定について

fixtureは読み込むデータのディレクトリを指定可能です 
例えば以下の様に指定をすれば　spec/fixtures 以下の users.csv ではなく 　spec/fixtures/itemshop 以下の users.csv を読み出します

```ruby
 describe ItemShopController do
  flextures( { dir:"itemshop" }, :users )
```

ただしMVCのフレームワーク上の開発の場合、テストデータを分けたいというのは

特定のモデルのメソッドやコントローラー上の挙動の場合が多いので、見分けやすいように置き場所やオプション名とを特別に設定しています

次の様に、コントローラー名とアクション名を引数として渡してやると
spec/fixtures/ 以下の controllers/itemshop/buy 以下にある users.csv を探します

```ruby
 describe ItemShopController do
  flextures( { controller:"itemshop", action:"buy" }, :users )
```

アクション名は特に指定は必要なく、コントローラー名だけの指定でも動作します
その場合は controllers/itemshop/ 以下にあるファイルが探索されます

このオプションと[階差ロード機能](階差ロード機能の説明)を使うことで
特別なデータが必要なテーブルだけ、決まった場所のディレクトリにファイルを設置して
テストを行う事ができるようになります

ちなみに、モデルの場合は以下の様な書式です
この場合は
spec/fixtures/ 以下の models/monster/attack 以下にある users.csv を探します
(methodは省略できます)

```ruby
 describe Monster do
  flextures( { models:"monsters", method:"attack", stair: true }, :users )
```

### minus オプションについて

例えば、データの作成日を毎回今日にしたいという場合、CSVファイルに既に登録されているデータは邪魔です
この様に指定すると、読み込んだCSVファイルから　created_at,updated_at　のデータを削除してデータを読み込みます

```ruby
 describe Monster do
  flextures( { minus:[:created_at,:updated_at], silent: true }, :users )
```

### strict オプションについて

strictオプションをONにすると、データの加工やnullのデータの補完などを一切行わないで
読み込みエラーが起きたときはそのままエラーをraiseします

```ruby
 describe Monster do
  flextures( { strict: true }, :users )
```

### unfilter オプションについて

unfilterオプションをONにすると、FactoryFilterの機能を停止して読み込みを行います

```ruby
 describe Monster do
  flextures( { unfilter: true }, :users )
```
