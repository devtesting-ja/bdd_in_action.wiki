# 1.5 Disadvantages and potential challenges of BDD

* 組織にBDDを導入するのは大変なので、そこのところを説明しておく

## 1.5.1 BDD requires high business engagement and collaboration

* BDDでは会話とフィードバックを重視する
* ステークホルダーが会話したがらない、プロジェクトが終わるまでフィードバックをくれない、とかだとちょっと厳しいかも

## 1.5.2 BDD works best in an Agile or iterative context

* BDDでは、要求分析プロセスを難しいものと考えているが、不可能だとは考えていない
* 最初に決めたことを、後から発展させていけばよい、ただそれだけ
* アジャイルで、イテラティブなやり方

## 1.5.3 BDD doesn’t work well in a silo

* 大規模開発では未だにサイロ型の開発をしてる
* ビジネス担当者と開発チームのやりとりがないのが一番の問題
* 要件決めの段階からテスターが参加していれば早めに気づけたものが、後半のテストフェーズで見つかってムダな修正が発生する

## 1.5.4 Poorly written tests can lead to higher test-maintenance costs

* 受け入れテストの自動化にはスキルが必要
* 適切な抽象を用いてテストを設計しなければ、思慮の足りないテストになってしまう
* 何も考えずに書かれたテストコードが大量にあると、それらはもうメンテできない
