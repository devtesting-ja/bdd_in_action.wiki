## 4.1 What is a "feature" ?

* アジャイル界隈はいろんな用語があってややこしい（see: Figure 4.2）
    * エピックにケイパビリティにフィーチャーにユースケースに……
    * アジャイルコミュニティはこのへんもっとうまくやればよかったのに！
* 本書では、ユーザーの要件についての議論をできるだけシンプルにできるような用語を選んだ
* 要するに、やりたいことは次のふたつ
    * 目に見える価値を定期的に届ける
    * 頻繁なフィードバックで、正しい方向に向かっているかどうかを確認する
* 要件を語るときにも、これらふたつの目標を意識する必要がある
    * その方法はいろいろあって、どれがベストかは場合による

----

ここで改めて、本書で使う用語を整理しておく。ここまでの章でも扱ったけど、ここで復習。

<dl>
<dt>ケイパビリティ</dt>
<dd>ユーザーやステークホルダーが、ビジネスゴールを実現したり作業をこなしたりできるようにするもの。実装に依存しない。例：「フライトを予約する」</dd>
<dt>フィーチャー</dt>
<dd>ケイパビリティを実現するために構築する、ソフトウェア的な機能。例：「オンラインでフライトを予約する」</dd>
<dt>ユーザーストーリー</dt>
<dd>フィーチャーを扱いやすい単位に分割して、作業を進めやすくするために使う。</dd>
<dt>サンプル（example）</dt>
<dd>あるフィーチャーがユーザーにとってどのように役立つのかを理解して、作業の指針とするために使う。</dd>
</dl>

----

### 4.1.1 Features deliver capabilities

開発者として、私たちはフィーチャーを構築する。エンドユーザーやステークホルダーが彼らのゴールを達成できるようにするためだ。

* フィーチャーは、ユーザーにケイパビリティをもたらすもの
* ビジネスの用語で表現する（マネジメント層にも理解できるようにする）
* かつてパッケージソフトウェアというものがあった時代に、パッケージの側面に書かれていた
* Flying High Airlinesの例に戻ると、
    * ケイパビリティ：「マイレージ会員情報の更新を簡単にできるようにする」
    * フィーチャー：「会員情報をオンラインで更新する」「有効期限が近づいた会員に、メールで通知する」（see: Figure 4.4）
* 「会員情報をオンラインで更新する」を「in order to... as a... I want...」形式にすると

    Feature: Online membership renewal

    In order to renew my membership more easily

    As a Frequent Flyer member

    I want to be able to renew my membership online

* 1行め フィーチャーのタイトル。コンテキストを設定する。インパクトマップにおける「How」
* 2行め このフィーチャーがサポートするビジネスゴールの概要。
* 3行め 誰がこのフィーチャーの影響を受けるのか。
* 4行め フィーチャーについての説明。

* エンドユーザーの視点ではなくステークホルダーの視点から要件を検討したほうがいいこともある

    Feature: Online membership renewal

    In order to reduce lost sales from lapsing memberships

    As Flying High sales manager

    I want members to be able to renew their membership online

* 興味深いポイントを示してくれる
    * 会員情報を更新してい欲しがっているのはセールスマネージャー
        * つまり、満足させるべきはマイレージ会員ではなくセールスマネージャーである
        * 会員は、会員情報の更新を常に求めているわけではない
* このフォーマットはBDD界隈でよく使われるものだが、別に「As a..., I want..., So that...」でもかまわない

### 4.1.2 Features can be broken down into more manageable chunks
### 4.1.3 A feature can be described by one or more user stories
### 4.1.4 A feature is not a user story
### 4.1.5 Epics are really big user stories
### 4.1.6 Not everything fits into a hierarchy