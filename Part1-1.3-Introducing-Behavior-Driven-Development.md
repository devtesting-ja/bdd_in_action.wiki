
## 1.3.3 BDD principles and practices

### DON’T WRITE AUTOMATED TESTS, WRITE EXECUTABLE SPECIFICATIONS

* ストーリーと具体例
    * 開発者がシステムを構築する上で頼りにする仕様の元ネタ。
    * フィーチャの受け入れ基準
    * 実際に作るものの明確なイメージ

* 受け入れ基準
    * 正しく作っていることを客観的に評価できる
    * 都度手動で評価するのはダルい
    * 受け入れテストを、自動受け入れテストにする。つまりexecutable specificationにする

* executable specification
    * アプリケーションが業務要件を満たしていることを検証するための自動テスト
    * 受け入れテストとして使えるし、完成したあとは回帰テストとして使える
    * figure 1.8（本文22ページ）

* executable specification as automated test
    * ストーリー、具体例のそれぞれの手順をテストコードにする
    * Cucumber/JBehave
    * JBehave の例（本文参照）

* 伝統的なテストとの違い
    * 自然言語っぽい
    * チームメンバー同士で議論した具体例と同じ用語を使っている
    * ただ振る舞いを検証するだけじゃなくて、コミュニケーションのツールになる
    * テスト結果のレポートは誰が見ても理解できる内容

* single source of truth
    * あるフィーチャがどのように実装されるべきなのかを示す（どのように振る舞うべきなのか？）
    * WordやWikiに仕様が書いてあるよりもずっとメンテナンスしやすい
    * BDDをやっているなら要件=executable specificationになるから

### DON’T WRITE UNIT TESTS, WRITE LOW-LEVEL SPECIFICATIONS

* BDDの恩恵
    * 受け入れテストを自動化するだけじゃない
    * BDDをやっていればコードの品質は高くなるし、しっかりとしたドキュメントもできる

* outside-in approach
    * 受け入れ基準を詳細化するところから始める
    * 受け入れ基準を満たすために必要なものを揃えていく
    * 受け入れ基準から期待結果を導出できるので、それを導くコードを書くのが開発者の仕事
    * ビジネス目標に関係しないフィーチャを作らないようになるので効率的

* BDDはより深くプロセスに浸透する
    * ユニットテストを書くんじゃなくて、executable specificationを書く（という気持ちが重要）
    * 受け入れ基準から自然と導かれる
    * figure 1.9（本文24ページ）
    * ステップ定義から、Accountクラスを設計するための詳細仕様（executable specification）が導かれる
    * 詳細仕様は伝統的なユニットテストで書いてもいいし、BDDに特化したツールで書いてもいい（figure 1.10 本文25ページ）

   