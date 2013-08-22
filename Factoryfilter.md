Document is now translating please wait....

# About Factoryfilter

When you want to translate and load data (or translate and dump data), factory filter is to solve this problem.

## FactoryLoadFilter

factory filter is ruby DSL (defined "config/flextures.factory.rb").
below sample, is translate and load users table data.
users table's "last_login_date" column data set 3 day before time.

```ruby
Flextures::Factory.define :users do |f| 
  f.last_login_date = 3.days.ago
end
```

if you cannot load table data, first you should test Model binding argument set!
Factory load filter second argument is used to bind ActiveRecord Model.
Almost problem is solved this method.

```ruby
Flextures::Factory.define :users, User do |f| 
  f.last_login_date = 3.days.ago
end
```

filter block can receive second, third argument

```ruby
Flextures::Factory.define :users do |f,filename,extention| 
  f.last_login_date = 3.days.ago
end
```

 argument | description
 ---------|--------------------------------------------------------
 1        | table name
 2        | file name
 3        | file extention(:csv　or :yml)

## FactoryDumpFilter

Factory dump filter translate dump data. 

Dump filter is written in "config/flextures.factory.rb"

below sample is password string to translate base64 encode.

```ruby
Flextures::DumpFilter.define :users, {
  :encrypted_password => lambda { |v| Base64.encode64(v) }
}
```

上の例は、パスワードを格納したカラムをエンコードしてダンプします
何らかの原因でデータの読み出し時に結果が変わってしまう場合
基本的にはBase64エンコードでバイナリにして吐き出して、ロード時にデコードしなおせば、吐き出せないデータはまずないので
これが安全策です
