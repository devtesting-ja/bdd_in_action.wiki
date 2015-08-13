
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

