# Factoryfilterについて

## FactoryLoadFilter

factory filter で使用するフィルタは
「config/flextures.factory.rb」に記述を行う

引数は通常、ActiveRecordのモデルを受け取るが
第２引数移行も実は受け取ることが出来る

 argument | description
 ---------|--------------------------------------------------------
 1        | csv,yamlから読み込んで生成したActiveRecordのモデル
 2        | 読込か書き込みかを引数で調べる。現在のバージョンでは「:load」のみ
 3        | 読み込んだファイルのファイル名
 4        | 読み込んだファイルの拡張子(:csv　または :yml　)

## FactoryDumpFilter

Dump時には、以下の様な書式で、ダンプするデータを加工する事が可能
この場合は、usersテーブルのencrypted_passwordカラムの値を加工して吐き出している
どうしてもダンプ時に加工しないといけないデータの場合に使用するが
基本的にはBase64エンコードでバイナリにして吐き出して、ロード時にデコードしなおせば、吐き出せないデータはまずないので
これが安全策

    Flextures::DumpFilter.define :users, {
      :encrypted_password => lambda { |v| Base64.encode64(v) }
    }
