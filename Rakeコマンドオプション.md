 option  | description
 --------|------------------------------------
 TABLE   | テーブル名を指定
 MODEL   | モデル名を指定
 DIR     | ディレクトリ名を指定
 FIXTUES | ファイル名前を指定
 FORMAT  | csvとyamlどちらで出力するかを指定
 T       | テーブル名を指定(TABlEのエイリアス)
 M       | モデル名を指定(MODELのエイリアス)
 D       | ディレクトリ名を指定(DIRのエイリアス)
 F       | ファイル名前を指定(FIXTURESのエイリアス)

テーブル名、モデル名のオプションは、複数のテーブル名をカンマ区切りで指定できます

    rake db:flextures:dump T=users,items