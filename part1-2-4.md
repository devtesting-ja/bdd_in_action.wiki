# 2.4 Implementation: building and delivering features

* アプリケーションのフィーチャを開発するBDDの中心的なサイクルを見ていく

* 前の節で学んだこと、理解したこと
    * ビジネスにフォーカスしたexampleの書き方
    * executable specificationに書き直すやり方
    * specificationを自動化するやり方
    * どういうコードを書かなければならないのか
    * executable specificationの実行結果から、豊かなレポートが生成できること、living documentationが生成できること

## 2.4.1 Going from examples to acceptance criteria

* acceptance criteria（以降は受け入れ基準）として、Jillに教えてもらった通勤利用者のexampleを使う
* 受け入れ基準を一言で説明するとこうなる
    * ステークホルダーやQAが、アプリケーションに期待するように動作しているかを判断するもの

* Jillとの会話は、問題領域を理解するためにいいことだった
    * もっと構造化された表現を採用していれば、より多くの情報を得ることが出来たはず
    * BDDでは次のようなフォーマットを使う
        * Gherkin記法と言われたりもするが、厳密には違う
        * GherkinはCucumberや関連するツールで使われているもので、ここで紹介しているやつはJBehaveでも使える

```
Given <a context>
When <something happens>
Then <you expect some outcome>
```

* この記法を使った example は次のようになる

```
# 1. この example の背景、文脈
Given Western line trains leave Parramatta at 7:58, 8:02, 8:08, 8:11
# 振る舞い
When I want to travel from Parramatta to Town Hall at 8:00
# 期待結果
Then I should be told to take the 8:02 train
```

* 前にJillと会話しているとき、一つの路線に二つの進路あると言っていたので、このGiven節は完全ではない。
    * 開始地点と方向を追加しないといけない。あるいは、到着地点を指定すれば方向は自動的に定まる。

* 書きなおしてみた

```
# 路線名と方向が追加された
Given Western line trains from Emu Plains leave Parramatta for Town Hall at 7:58, 8:00, 8:02, 8:11
When I want to travel from Parramatta to Town Hall at 8:00
Then I should be told to take the 8:02 train
```

* このexampleについて話をしているときは気づかなかったけど、乗車券を買って、正しい電車に乗り換えるまで2分しかない
* 乗り遅れるかもしれないので、もう少し後の出発時刻についても記載しておくべきだろう

* さらに書きなおしてみた

```
# 発車時刻が増えたのでより具体的になった
Given Western line trains from Emu Plains leave Parramatta for Town Hall at 7:58, 8:00, 8:02, 8:11, 8:14, 8:21
When I want to travel from Parramatta to Town Hall at 8:00
# したがって、到着時刻も増える
Then I should be told about the trains at: 8:02, 8:11, 8:14
```

* このexampleを複雑な要件としてまとめ上げる前に、これらを受け入れ基準としてexecutable specificationにするやり方を見ていこう
* JBehave Maven Git を使う

## 2.4.2 Setting up Maven and Git

省略

```
# Maven のインストール
$ brew install maven

# サンプルソースコード
$ git clone git@github.com:bdd-in-action/chapter-2.git
or
$ git clone https://github.com:bdd-in-action/chapter-2.git

# ディレクトリを移動して
$ cd chapter-2/train-timetables

# テストを実行
$ mvn verify

# テスト結果を見る
$ 

# 0から作りたいときは start ブランチから始めるとよい
$ git checkout -b start origin/start
```
## 2.4.3 Executable specifications: automating the acceptance criteria

* 受け入れ基準を構造化されたexampleにしておくといろいろ便利なことがある
    * ビジネスのニーズや求めていることについて議論する出発点になる
    * 読み間違いを防げるし、抽象的に書いたものと比べて誤解されにくい
    * 何よりも自動化しやすい
* BDD のツールでは独自の言語（DSL？）を使う
    * ここでは JBehave のシナリオを使う
    * 前に示したexampleにちょっと追加したもの
    * train-timetables/src/test/resources/stories/itineraries/find_next_train_departures.story

Listing 2.1 Acceptance criteria expressed in JBehave

```
# ストーリーのタイトル
Find out what time the next trains for my destination station leave

# ストーリーの説明。自由記述
Narrative:
In order to to plan my trips more effectively
As a commuter
I want to know the next trains going to my destination

# ここからシナリオ
Scenario: Find the optimal itinerary between stations on the same line
# 事前条件
Given Western line trains from Emu Plains leave Parramatta for Town Hall at 7:58, 8:00, 8:02, 8:11, 8:14, 8:21, 8:31, 8:36
# テストしたいアクション（振る舞い？）
When I want to travel from Parramatta to Town Hall at 8:00
# 期待結果
Then I should be told about the trains at: 8:02, 8:11, 8:14, 8:21
```

* JBehave では
    * 一つのシナリオに