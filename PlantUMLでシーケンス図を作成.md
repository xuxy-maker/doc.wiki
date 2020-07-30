# PlantUMLでシーケンス図を作成

[TOC]



## メモ
- ライフラインの活性区間 (activation) と終了

	ライフラインの上に描かれる長方形は「活性区間 (activation)」で、その区間の間はオブジェクトがアクティブな状態になっていることを表します。 活性区間は、activate と deactivate で示します。
ライフラインの終了（生存期間の終わり）を示すには、deactivate の代わりに destory で示します（×が表示されます）。



- 参加者 (participant) の生成と削除

	参加者 (participant) の生成と削除には、create と destroy を使用します。
create <participant>: オブジェクトを生成する
destroy <participant>: オブジェクトを削除する


- ループと条件分岐

	シーケンス図は制御ロジックのモデル化には適していませんが、下記のような相互作用フレームを使用することで、ループ処理や条件分岐を表現することができます。

	alt ~ else ~ end: ガード条件に一致した部分だけを実行する。

	opt ~ end: ガード条件に一致した場合のだけ実行する（上記の特殊バージョン）。

	loop ~ end: ガード条件に一致する限り繰り返し実行する。



- ノート (note) を付ける

	*メッセージのノート*

	メッセージの定義の次の行で、note left や note right を使用すると、そのメッセージに対してのノート（注釈）を表示することができます。


	*ライフライン（生存線）のノート*

	note left of、note right of、note over を使用すると、参加者（participant) に対するノートを表示することができます。

>>note left of <participant> [色]: テキスト: ライフラインの左側にノートを表示

>>note right of <participant> [色]: テキスト: ライフラインの右側にノートを表示

>>note over <participant> [色]: テキスト: ライフラインに重ねる形でノートを表示


- コメント

	' 行コメント

	/'
	 ブロックコメント
	'/





## オブジェクトを追加


```
@startuml
	actor Client
	participant API
	database DB

	hide footbox
@enduml
```

@startuml
	actor Client
	participant API
	database DB

	hide footbox
@enduml

<br> <br> 

```
@startuml
hide footbox

participant 汎用的な参加者
actor アクター
boundary バウンダリオブジェクト
control コントロールオブジェクト
entity エンティティオブジェクト
database DB
collections コレクションオブジェクト

/' 空白や記号のような通常の文字以外を使いたい場合 "" で囲う '/
participant "a Article:SpecialArticle"
@enduml
```


@startuml
hide footbox

participant 汎用的な参加者
actor アクター
boundary バウンダリオブジェクト
control コントロールオブジェクト
entity エンティティオブジェクト
database DB
collections コレクションオブジェクト

/' 空白や記号のような通常の文字以外を使いたい場合 "" で囲う '/
participant "a Article:SpecialArticle"
@enduml





## メッセージを追加

```
@startuml
	actor Client
	participant API
	database DB
	hide footbox

	Client -> API : MessageA
	API -> DB : MessageB
	API <-- DB : MessageC
	Client <-- API : MessageD
@enduml
```
***

@startuml
	actor Client
	participant API
	database DB
	hide footbox

	Client -> API : MessageA
	API -> DB : MessageB
	API <-- DB : MessageC
	Client <-- API : MessageD
@enduml


<br> <br> 


## 実行時間を追加

```
@startuml
	actor Client
	participant API
	database DB
	hide footbox

	Client -> API : MessageAAA
	activate API
	  API -> DB : MessageBBB
	  activate DB

	  API <-- DB : MessageCCC
	  deactivate DB

	  Client <-- API : MessageDDD
	  deactivate API
@enduml
```

---

@startuml
	actor Client
	participant API
	database DB
	hide footbox

	Client -> API : MessageAAA
	activate API
	  API -> DB : MessageBBB
	  activate DB

	  API <-- DB : MessageCCC
	  deactivate DB

	  Client <-- API : MessageDDD
	  deactivate API
@enduml


## グルーピングを追加

```
@startuml
actor Client
participant API
database DB
hide footbox

Client -> API : MessageAAA
activate API
  group データベースバッチ処理 
    API -> DB : MessageBBB
    activate DB

    API <-- DB : MessageCCC
    deactivate DB
  end

  Client <-- API : MessageDDD
deactivate API
@enduml
```
---


@startuml
actor Client
participant API
database DB
hide footbox

Client -> API : MessageAAA
activate API
  group データベースバッチ処理 
    API -> DB : MessageBBB
    activate DB

    API <-- DB : MessageCCC
    deactivate DB
  end

  Client <-- API : MessageDDD
deactivate API
@enduml



## 境界線を追加

```
@startuml
	actor Client
	participant API
	database DB
	hide footbox

	== Step 1 ==

	Client -> API : MessageAAA
	activate API
	  group XXXXX
		API -> DB : MessageBBB
		activate DB

		API <-- DB : MessageCCC
		deactivate DB
	  end

    Client <-- API : MessageDDD
	deactivate API

	== Step 2 ==

	Client -> API : MessageAAA
	activate API
	  group XXXXX
		API -> DB : MessageBBB
		activate DB

		API <-- DB : MessageCCC
		deactivate DB
	  end

	  Client <-- API : MessageDDD
	deactivate API
@enduml
```
---


@startuml
actor Client
participant API
database DB
hide footbox

== Step 1 ==

Client -> API : MessageAAA
activate API
  group XXXXX
    API -> DB : MessageBBB
    activate DB

    API <-- DB : MessageCCC
    deactivate DB
  end

  Client <-- API : MessageDDD
deactivate API

== Step 2 ==

Client -> API : MessageAAA
activate API
  group XXXXX
    API -> DB : MessageBBB
    activate DB

    API <-- DB : MessageCCC
    deactivate DB
  end

  Client <-- API : MessageDDD
deactivate API
@enduml




## 注釈を追加

```
@startuml
actor Client
participant API
database DB
hide footbox

== borderAAA ==

Client -> API : MessageAAA
note left: 注釈1

activate API
  group XXXXX
    API -> DB : MessageBBB
    activate DB

    API <-- DB : MessageCCC
    deactivate DB
  end

  Client <-- API : MessageDDD
  note right: 注釈2
deactivate API

== borderBBB ==

Client -> API : MessageAAA
activate API
  group XXXXX
    API -> DB : MessageBBB
    activate DB

    API <-- DB : MessageCCC
    note left
      注釈3
      注釈3
      注釈3
    end note

    deactivate DB
  end

  Client <-- API : MessageDDD
deactivate API
@enduml
```

@startuml
actor Client
participant API
database DB
hide footbox

== borderAAA ==

Client -> API : MessageAAA
note left: 注釈1

activate API
  group XXXXX
    API -> DB : MessageBBB
    activate DB

    API <-- DB : MessageCCC
    deactivate DB
  end

  Client <-- API : MessageDDD
  note right: 注釈2
deactivate API

== borderBBB ==

Client -> API : MessageAAA
activate API
  group XXXXX
    API -> DB : MessageBBB
    activate DB

    API <-- DB : MessageCCC
    note left
      注釈3
      注釈3
      注釈3
    end note

    deactivate DB
  end

  Client <-- API : MessageDDD
deactivate API
@enduml

<br><br> <br><br> <br><br>



## 凡例

### 問題領域寄りの図


```
@startuml
/' define participants '/
actor ユーザー
boundary ホーム画面
boundary 検索ビュー
boundary 検索結果画面
entity 記事検索
entity 記事一覧

/' messages '/
ユーザー -> ホーム画面 : access
create 検索ビュー
ホーム画面 -> 検索ビュー : display

ユーザー -> 検索ビュー : input keyword

検索ビュー -> 検索ビュー : validateKeyword
検索ビュー -> 記事検索 : search(keyword)
記事検索 -> 記事一覧 : new
記事検索 --> 検索ビュー : 記事一覧

create 検索結果画面

alt exists 記事一覧
   検索ビュー  -> 検索結果画面 : display
else
   検索ビュー -> ホーム画面 : display with message
end
@enduml

```

@startuml
/' define participants '/
actor ユーザー
boundary ホーム画面
boundary 検索ビュー
boundary 検索結果画面
entity 記事検索
entity 記事一覧

/' messages '/
ユーザー -> ホーム画面 : access
create 検索ビュー
ホーム画面 -> 検索ビュー : display

ユーザー -> 検索ビュー : input keyword

検索ビュー -> 検索ビュー : validateKeyword
検索ビュー -> 記事検索 : search(keyword)
記事検索 -> 記事一覧 : new
記事検索 --> 検索ビュー : 記事一覧

create 検索結果画面

alt exists 記事一覧
   検索ビュー  -> 検索結果画面 : display
else
   検索ビュー -> ホーム画面 : display with message
end
@enduml


### 解決領域寄りの図

  WEBのMVCフレームワークの「Ruby on Rails」上に適応させたシーケンス図です。

```
@startuml
actor ユーザー
ユーザー -> "a HomeController" : access
activate "a HomeController"
"a HomeController" -->> ユーザー : rendering 検索ビュー
deactivate "a HomeController"

ユーザー -> "an ArticleSearchResultController" : キーワードを入力して送信
activate "an ArticleSearchResultController"
"an ArticleSearchResultController" -> "an ArticleSearcher" : search(keyword)

activate "an ArticleSearcher"
"an ArticleSearcher" -> "an ArticleSearcher" : validates
"an ArticleSearcher" -->> "an ArticleSearchResultController" : IllegalArgumentException

"an ArticleSearchResultController" -> "a HomeController" : redirect
note bottom : 「キーワードを入力してください」メッセージ

"an ArticleSearcher" -> "an Article Class" : query
activate "an Article Class"
"an Article Class" -->> "an ArticleSearcher" : return Article::ActiveRecordRelation
deactivate "an Article Class"
"an ArticleSearcher" -->> "an ArticleSearchResultController" : return Article::ActiveRecordRelation
deactivate "an ArticleSearcher"

"an ArticleSearchResultController" -> "an Article::ActiveRecordRelation" : order(publish_date: desc)
activate "an Article::ActiveRecordRelation"
deactivate "an Article::ActiveRecordRelation"

"an ArticleSearchResultController" -> "an Article::ActiveRecordRelation" : page(0)
activate "an Article::ActiveRecordRelation"
deactivate "an Article::ActiveRecordRelation"

"an ArticleSearchResultController" -->> ユーザー : rendering
deactivate "an ArticleSearchResultController"
@enduml
```


@startuml
actor ユーザー
ユーザー -> "a HomeController" : access
activate "a HomeController"
"a HomeController" -->> ユーザー : rendering 検索ビュー
deactivate "a HomeController"

ユーザー -> "an ArticleSearchResultController" : キーワードを入力して送信
activate "an ArticleSearchResultController"
"an ArticleSearchResultController" -> "an ArticleSearcher" : search(keyword)

activate "an ArticleSearcher"
"an ArticleSearcher" -> "an ArticleSearcher" : validates
"an ArticleSearcher" -->> "an ArticleSearchResultController" : IllegalArgumentException

"an ArticleSearchResultController" -> "a HomeController" : redirect
note bottom : 「キーワードを入力してください」メッセージ

"an ArticleSearcher" -> "an Article Class" : query
activate "an Article Class"
"an Article Class" -->> "an ArticleSearcher" : return Article::ActiveRecordRelation
deactivate "an Article Class"
"an ArticleSearcher" -->> "an ArticleSearchResultController" : return Article::ActiveRecordRelation
deactivate "an ArticleSearcher"

"an ArticleSearchResultController" -> "an Article::ActiveRecordRelation" : order(publish_date: desc)
activate "an Article::ActiveRecordRelation"
deactivate "an Article::ActiveRecordRelation"

"an ArticleSearchResultController" -> "an Article::ActiveRecordRelation" : page(0)
activate "an Article::ActiveRecordRelation"
deactivate "an Article::ActiveRecordRelation"

"an ArticleSearchResultController" -->> ユーザー : rendering
deactivate "an ArticleSearchResultController"
@enduml