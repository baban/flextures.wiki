Document is now translating please wait....

# About Unit test support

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

When you use flextures in Shoulda, same Rspec
but flextures function is callable only 'context' blocks

```ruby
class LoadTest < Test::Unit::TestCase
  context "context" do
    flextures :users
```

## other functions

 method name                    | description
 -------------------------------|--------------------
 flextures_delete(table_names)  | delete loaded datas
 flextures_set_options(options) | set context's default option 

## load options

 option     | description
 -----------|----------------------------------------------------------------------------------------
 dir        | set fixtures file directory
 minus      | ここで指定されたカラムのデータは読み込む前に破棄されて、FactoryFilterやfixturesが保管したものが引き渡されます
 silent     | forbiddon error messages
 stair      | [階差ロード機能](階差ロード機能の説明)をONにします
 strict     | データのロード時に値の補完を自動で行わないでエラーをそのままraiseします
 unfilter   | FactoryFilterを適応しないでデータのロードを行います
 controller | set fixtures file directory. directory is "controllers/:controller_name/"
 action     | set fixtures file directory. directory is "controllers/:controller_name/:action_name"
 model      | set fixtures file directory. directory is "models/:model_name"
 method     | set fixtures file directory. directory is "models/:model_name/:action_name"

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

### unfilter option

unfilterオプションをONにすると、FactoryFilterの機能を停止して読み込みを行います

```ruby
 describe Monster do
  flextures( { unfilter: true }, :users )
```
