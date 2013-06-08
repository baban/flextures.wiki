# Unit test supportの説明

flexturesはRspecやShoulda等のユニットテストツールから、データを呼び出すための関数を用意しています

## Rspecの場合

Rspecの場合は通常のfixtureと同じようにflexturesの関数名でデータを読み出すことが出来ます

```ruby
 describe ItemShopController do
  flextures :users, :items
```

何らかの事情で、テーブル名と違うファイル名であったり、違うディレクトリへの設置を行いたい場合は
ハッシュの引数で渡してやることで、テーブル名とファイル名を指定する事が出来ます

```ruby
 describe ItemShopController do
  flextures :items, :users => "itmshop/users" # load "itemshop/users.csv"
```

