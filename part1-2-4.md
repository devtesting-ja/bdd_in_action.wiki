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

* 前にJillと会話しているとき、一つの路線には上りと下りがあると言っていたので、このGiven節は完全ではない。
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
    * `src/test/resources/stories/itineraries/find_next_train_departures.story`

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
    * 一つのストーリー（.story）に複数のシナリオ
    * そのまま並べると破綻するので機能ごとにグループ化するといい
    * .story ファイルは stories ディレクトリに置く
    * サンプルプロジェクトだと3つにわけている
        * itineraries（経路計算と出発到着時刻の算出）
        * commuters（通勤利用者向けの経路情報）
        * notifications（通勤利用者向けの遅延通知）
    * narrative.txt にはその機能グループのタイトルと短い説明を書く
        * ドキュメント化するときはあったほうがよい

```
# 機能グループの名前
Itineraries and timetables
# 説明
Providing real-time information on timetables and itineraries.
```

* シナリオファイルがあればとりあえずJBehaveを実行できる
* `mvn verify` してみましょう
* `target/site/thucydides` にレポートが出力される
    * figure 2.4 のようなレポートが見れる


* ポイント
    * シナリオはただのテキストから executable specification になった
    * 自動ビルドの一部として実行できるようになった
    * フィーチャの実装が完了したかどうかを判断できるようになった
    * こういうテストをプロセスの最初に実行するときは pending としてマークする
        * BDD的には、「自動化テストは用意されたけど、まだ実装されていない」という意味になる
    * フィーチャの実装が終わって、受け入れテストが通ったら、passed になる
        * つまりフィーチャに関する作業が完了したということ

* living documentation
    * ただのテストレポートじゃない
    * まだテストされていないものも含めた要件の状態を表す
    * プロジェクト、プロダクトの全体的な状況が分かりやすくなる
    * thucydides のレポートから Requirement のタブを御覧ください
    * 前に議論していた抽象度を高くした要件が見れる（この時点ではまだ何も完了してないけど）

* シナリオを自動化するやり方を見る前に、他のシナリオを見てみましょう
    * アプリケーションの重要な機能
        * 通勤利用者に対して、到着地点に到着する時刻を教えること
    * Jillが教えてくれたexampleからシナリオを起こしてみよう→Listing 2.3
    * `src/test/resources/stories/itineraries/calculate_estimated_arrival_times.story`
    * 新要素 Examples が登場
    * 

```
# シナリオの名前
Tell travellers when they will arrive at their destination
# シナリオの説明
Narrative:
In order to plan my voyage more effectively
As a commuter
I want to know what time I will arrive at my destination
# シナリオ
Scenario: Calculate arrival times
# 事前条件
Given I want to go from <departure> to <destination>
And the next train is scheduled to leave at <departure-time> on the <line> line
# アクション（振る舞い）
When I ask for my arrival time
# 期待結果
Then the estimated arrival time should be <arrival-time>
# それぞれの行がテストデータになる
Examples:
| departure  | destination | departure-time 	| line      | arrival-time |
| Parramatta | Town Hall   | 8:02				| Western   | 8:29         |
| Epping     | Central     | 8:03				| Northern  | 8:48         |
| Epping     | Central	   | 8:07				| Newcastle	| 8:37         |
| Epping	 | Central	   | 8:13				| Epping	| 8:51         |
```

* シナリオに登場する言葉はユーザーの使う言葉にすごく近い

## 2.4.4 Automated tests: implementing the acceptance criteria

* 受け入れテストを自動化するために必要な作業を進める
* ロジックについて受け入れ基準を検証するためのコードは自分で書かなければならない

* テストランナーは AcceptanceTestSuite.java
    * JUnit のテストランナー互換？
* ステップ定義は steps ディレクトリの下に配置
    * メソッドに @Given @When @Then アノテーションを付けたクラスを置く
    * シナリオごとではなさそう…

* ステップ定義がプロダクトコードの起点になる
    * フィーチャを組み立てるために必要なものだから

* 最初は @Then を用意してみる
    * 期待結果
    * 到着時刻のリストが欲しい、という実装例
    * JBehaveが@Thenの文字列を解析して、メソッドの引数に渡す
    * @Pendingも外したので実行されるようになる
    * 実装してないのでコンパイルエラーになる

* たとえば、このフィーチャをいくつものWebサービスで組み立てようとしたらどうなるか
    * 旅程サービスが必要になるけど、どんなサービスにするか考えないといけない
    * 自分で書いてみるのが一番効率的
        * きれいで、リーダブルで、ドキュメントを備えたAPIを用意できる
    * 次の出発時刻を探すサービスのAPIがあるとしたらこんな感じになる

```
proposedTrainTimes = itineraryService.findNextDepartures(departure, destination, startTime);
```

* @Whenを実装してみた
    * 受け入れ基準を通すには `findNextDepartures` メソッドを実装しないといけない
    * ここで受け入れテストからユニットテストにギアを切り替える

* 受け入れテスト
    * 抽象度の高い、E2Eな振る舞いを実際に動かすために使われる
    * アプリケーションの全スタックを通す
* ユニットテスト
    * コンポーネントを組み立てて振る舞いを実装するために使われる
    * コンポーネントを単独で動かす

* この本はBDDの本なので、ユニットテストには普通のツールよりもBDDっぽいSpockを使う

* JBehaveのシナリオに書いた受け入れ基準を、ユニットテストとして進めていく
    * src/test/groovy に配置する
    * JBehaveのテストとSpecificationは基本的に同じものを指している
    * 本文参照（51ページ）
        * Spock の given when then の形式で ItineraryService をテストしてる
    * Specificationがエラーになったら、今度こそプロダクトコードの実装を始められる
    * 本文参照（51ページ）
        * iteneraryサービスの責務
            * 時刻表に基づいて到着時刻と経路の詳細を算出すること
        * 時刻表は別の関心ごとになるので、別サービスにしておくのが筋
        * `TimeTableService`
            * 出発地点と到着地点を指定すると、運行情報を返す
            * 指定された運行情報について、特定の駅における到着時刻を返す
    * Specificationでは、TimeTableServiceをモックにして先に進めていく

### Exercise 2.1

* TimeTableService のもう一つの機能を実装してみましょう。
* 他に必要なサービスがあれば、同じようにモックして、テストして、実装しましょう
* モックしているものが全て実装できたら、受け入れ基準を通るようになっているはずです

## 2.4.5 Tests as living documentation

* 受け入れテストの成功している度合いは、具体的な進捗の指標になる
* pendingじゃないテストは成功するか失敗するかのどちらかになる
* 全部成功しているなら、フィーチャが完了しているのでリリースできます、と言い切れるはずだ

* テストの状態
    * アプリケーションの品質を表すだけじゃない
    * 開発の進み具合を測ることもできる
    * 受け入れ基準の総数と、成功したテストの数を突き合わせれば、どれだけの仕事が完了していて、どれだけの仕事が残っているのかを表すようになる
    * pendingの数と突き合わせると、普段の平均的な速度が分かるようになる






