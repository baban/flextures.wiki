Document is now translating please wait....

configuration file is written in "config/flextures.config.rb" 

```ruby
module Flextures
  # data dump directory change "spec/fixtures/" to "test/fixtures/" 
  Config.fixture_load_directory = "test/fixtures/"
  Config.fixture_dump_directory = "test/fixtures/"
end
```

option                 | description
-----------------------|------------------------
fixture_load_directory | change data load directory(default "spec/fixtures/")
fixture_dump_directory | change data dump directory(default "spec/fixtures/")
init_all_tables        | when you start flextures, before all table data clean?(default 'false')
options                | other options
table_load_order       | high priority load table

### init_all_tables

if this vale is 'true', all table data is truncated, before start flexture.

```ruby
module Flextures
  Config.init_all_tables = true
end
```

### options

flextures default load option.
options is same as [Unit Test Supportの説明](Unit Test Supportの説明).

```ruby
module Flextures
  Config.options = { cache: true }
end
```

### table_load_order

table_load_orderは読み込みたいテーブルの順番を配列で指定することが出来るオプションです
通常テーブルの読み込む順が影響するようなことはないのですが
factory filterから、他のテーブルのデータを参照する場合
データがまだ読み込まれていないテーブルのデータを参照してしまう場合があるのでこのオプションはあります

通常はマスターデータのテーブルだけ先に読み込むように設定をしていれば
読み込むデータが存在しないような自体にはならないでしょう

```ruby
module Flextures
  Config.table_load_order = ["item_masters"]
end
```
