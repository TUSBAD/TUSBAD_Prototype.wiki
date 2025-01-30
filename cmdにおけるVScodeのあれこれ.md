拡張機能でついてくるVScodeで書くやつの解説

# imp-docの書き方
[ちぇん氏のQiita](https://qiita.com/ChenCMD/items/1c3092e58a13cc6e6697)  
[提唱者による公式ガイド](https://github.com/Arcensoth/imp-spec/blob/master/docs/imp_doc.md) ここが見やすいかも  
簡単に説明するなら、mcfunctionの可読性とオブジェクト指向でいうポリモーフィズム(アクセス指定子による要素の隠蔽)を取り入れたような書き方ができる。  
最初にfunctionのpathを書き、このfunction内での処理を簡潔に説明する。ここに記載することによって、関数に対しホバーした際に処理の概要を閲覧することが可能になる。  
  
例:  
```example:sample/test.mcf
#> example:sample/test
#
# テスト用function
```
上記の場合、`example:sample/test`と書くとホバーすればテスト用functionというのが見れるようになる。そのためここにファイル内の処理を書いておけばこの先で実行される処理の内容がわかりやすくなる。  
この下にプログラム言語であればクラスにつけるアクセス修飾子(publicやprivate)の意味を果たすシンボルを書く。  
知らない人向けに説明するなら、このfunctionを呼べる範囲を指定する形。  
基本的には`@within`を使用する。このwithinは指定したfunctionpathからでしか呼べない用にする。読んだ場合はintellisense(予測変換)でエラーが出る。  
例:  
```example:sample/test.mcf
#> example:sample/test
#
# テスト用function
#
# @within example:sample/test_2
# ↑以外からexample:sample/testを呼び出すとVScode上でエラー(うにゃうにゃ)がでる
```  
他にも色々あるんですが、それ以外の場合共通処理を作るときに`@public`か`@api`を使うくらいだと思います。  

また、アクセスの範囲を指定するだけでなくfunction内での入出力で使用するscoreboardやstorageを書くこともできます。  
`@input`/`@output`を書き、該当オブジェクトを書くと明示可能です。今のところわかりやすい以外のメリットはなかったはず。  
例:  
```example:sample/test_2.mcf
#> example:sample/test_2
#
# テスト用functionその2
#
# 範囲の宣言
# @within example:sample/test
# 
# このfunction内で使う変数の宣言(tabとかで整理しとくと見やすいかも)
# @input
# storage tusb_ad:api attribute.health
# storage tusb_ad:api attribute.damage
# @output
# storage tusb_ad:api return.result
```

# declareの書き方
とりあえず[ここ](https://github.com/ChenCMD/datapack-helper-plus-JP/wiki/Declare-Comment)  
利用用途は、予測変換に出すためってのと、この値を使ってますよ～ってのが見やすくなるから。  
まあ今のSpyglass(DHP)だと機能しないらしいんだけどね、、  
TSBなんかで使われているindex_d.mcfは同一ファイル内にあるmcfファイル全てにこれらを適応するファイル。  