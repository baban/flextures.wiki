 option  | description
 --------|------------------------------------
 TABLE   | テーブル名を指定
 MODEL   | モデル名を指定
 DIR     | ディレクトリ名を指定
 FORMAT  | 入出力するファイルのタイプを設定します(csvかymlのみ受け付けます)
 FIXTUES | ファイル名前を指定
 FILE    | ファイル名前を指定(FIXTURESと同じ)
 OPTION  | その他のオプション(オプションは後述します)
 PLUS    | dump時に指定した名前のカラムを追加してdumpします 
 MINUS   | 指定した名前のカラムを削除してload、dumpを行います
 T       | テーブル名を指定(TABlEのエイリアス)
 M       | モデル名を指定(MODELのエイリアス)
 D       | ディレクトリ名を指定(DIRのエイリアス)
 F       | ファイル名前を指定(FILEのエイリアス)

テーブル名、モデル名のオプションは、複数のテーブル名をカンマ区切りで指定できます

    rake db:flextures:dump T=users,items

出力するファイルとテーブルの名前を切り替えたい場合はFILEオプションでファイル名を指定してやることで出来ます

    rake db:flextures:dump T=users F=users2 # users2.csvを出力

OPTIONで設定できる値は以下の様になっています

 option   | description
 ---------|------------------------------------
 stair    | 階差ロード機能を使用します
 sillent  | エラーメッセージなどの表示を抑制します
 unfilter | FactoryFilterを使用しないようにします
 

