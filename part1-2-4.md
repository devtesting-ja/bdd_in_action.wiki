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
    * もっと体系的なやり方を採用していれば、より多くの情報を得ることが出来たはず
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
