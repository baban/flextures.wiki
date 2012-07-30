暗号化や特殊なデータ形式でyamlやCSVの中にdumpしようとするとデータが壊れるなど
事情のあるカラムの場合、dump filteやload filterを利用することで正常にデータを吐き出したり読み込んだりできます

例えば、現在rails関係のログイン認証のデファクトスタンダードであるdeviceでは
暗号化されたパスワードをdumpするとそのデータが破壊されしまいます
その場合は以下の様なフィルタを config/flextures.factory.rb 以下に記述すると正常にロード＆ダンプできます

 Flextures::Factory.define :users do |f|
   f.encrypted_password=Base64.decode64(f.encrypted_password)
 end

 Flextures::DumpFilter.define :users, {
   encrypted_password:->(v){ Base64.encode64(v) }
 }

基本的にデータはダンプ時にBase64エンコードして、ロード時にデコードを行えばどのような特殊なデータも扱えるはずです
まぁ、再編集できなくなりますけどね