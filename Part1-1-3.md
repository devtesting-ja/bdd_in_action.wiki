# 1.3 Introducing Behavior Driven Development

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
    * 最終的にたくさんの具体例を盛り込んだ詳細仕様ができあがる上に、開発者は楽しみながら進められる

#### Unit testing the space shuttle

* 優秀な開発者はユニットテストの重要性を理解している
* IBMのFederal System部門（連携システム部門？）が、1970年代後半にNASAのスペースシャトル打ち上げ用管制システムを構築するときの例を紹介
    * 「期待結果について、数学的な意味での等価性、あるいは、完全な実行パスを保証すること。」
    * 「アルゴリズム、および実行パスについては、外部資料およびSDS（システム設計方針書？）と照らし合わせること。」

### DELIVER LIVING DOCUMENTATION

* executable specificationの実行結果（テストレポート）は、チーム全体のドキュメントとして有用（figure 1.11 26ページ）
* 常に最新だし、手で修正しなくてもいい
* 共通の言葉を使っているので読みやすい
    * Webアプリケーションだったらスクリーンショットも付いてくる
* どんな関係者にとっても有用（figure 1.12 27ページ）
    * 受け入れ基準を自動化受け入れテストにしたものは、チーム全体の役に立つ
    * executable specificationは技術ドキュメントとして役に立つ

### USE LIVING DOCUMENTATION TO SUPPORT ONGOING MAINTENANCE WORK

* living documentation/executable specificationはプロジェクトが完了した後でも有用であり続ける
* つまりメンテしやすい
* 一般的にメンテナンスにはソフトウェア開発の40%から80%のコストが費やされる（Robert L. Glass）
    * [ソフトウエア開発 55の真実と10のウソ](http://www.amazon.co.jp/%E3%82%BD%E3%83%95%E3%83%88%E3%82%A6%E3%82%A8%E3%82%A2%E9%96%8B%E7%99%BA-55%E3%81%AE%E7%9C%9F%E5%AE%9F%E3%81%A810%E3%81%AE%E3%82%A6%E3%82%BD-%E3%83%AD%E3%83%90%E3%83%BC%E3%83%88%E3%83%BBL%E3%83%BB%E3%82%B0%E3%83%A9%E3%82%B9/dp/4822281906)
* BDDをやっていると、ある種の不具合は激減するらしい（でも完全には無くならないらしい）
* リリースした後、不慣れな別のチームに保守作業が回されることがある
* BDDをやっていれば、そんな人たちがとっかかりをつかめるようになる
* executable specificationは銀の弾丸ではないので、いとも簡単に問題を解決してくれるわけではない
