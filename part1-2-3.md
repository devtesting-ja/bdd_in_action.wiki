# 2.3 Requirements analysis: discovering and understanding features

* アプリケーションにとってのビジネス目標がわかれば、必要なフィーチャについて議論できるようになる
* 基本的には次のようなフィーチャが必要だという結論に至った
    * 旅行者に最適な経路を提供する
    * 運行遅延などを、旅行者に対してリアルタイムで通知する
    * 通勤ユーザーは、自分のお気に入り地点を登録できる
    * 普段乗っている電車が遅れているときは、通勤ユーザーに通知する

## 2.3.1 Describing features

* フィーチャに関する基本的な考え方を詳しく
* アジャイルチームは短い形式（インデックスカードに収まるくらい）を好む
* ユーザーストーリー

```
In order to <achieve a business goal or deliver business value>
As a <stakeholder>
I want <something>
```

* 順番が重要
    * ビジネス価値を提供するものでなければならない
    * 誰のためのフィーチャなのか明らかにする
    * どんなものなのかは最後に

* ビジネス目標に貢献していることを担保する、ので、要件が変更になるリスクを最小化できる
* 具体例

```
In order to plan my trips more effectively
As a commuter
I want to know the optimal itinerary between two stations
```

* アジャイル界隈で古くから使われている形式もある

```
As a <stakeholder>
I want <something>
So that <I can achieve some business goal>
```

* 開発者が要件を理解することを助けるためのもの
* 具体例

```
As a commuter
I want to know the best way to travel between two stations
So that I can get to my destination quickly
```

* どちらの形式を使うのかはチームの選択

## 2.3.2 Breaking features down into stories

* フィーチャは着手できる程度に詳しくなっていればよい、でも、より小さなフィーチャに分割することもよくある
* アジャイルプロジェクトでは…
    * フィーチャをユーザーストーリーに分割する
    * ユーザーストーリーは問題の一面を表している
    * 一回のイテレーションでリリースできるくらいの大きさ
* "Provide travellers with optimal itineraties"は一度のリリースで扱うには大きすぎる
    * 開発者としては、経路を特定するには電車の乗り継ぎを考えないといけないはずで、かなり大変そう…
    * 全部作る前にユーザーインターフェイスについてフィードバックが欲しい
* ストーリーに分割
    * 同じ路線上の駅間の最適な経路を見つける
    * 目的駅に向けて出発する次の電車の発車時刻を見つける
    * 異なる路線上の駅間の最適な経路を見つける

```
Story: Find the optimal itinerary between stations on the same 
In order to get to my destination on time
As a commuter
I want to know what train I should take
```

```
Story: Find out what time the next trains for my destination station leave
In order to plan my trips more effectively
As a commuter
I want to know the next trains going to my destination
```

```
Story: Find the optimal itinerary between stations on different lines
In order to get to my destination on time
As a commuter
I want to know what train I should take
And details for any connections I need to make
```

* これらのストーリーは決して変えられない仕様というわけではない
* ステークホルダーからのフィードバックに基づいて、ストーリーを洗練したり、削除したり、追加したり

## 2.3.3 Illustrating the stories with examples

* フィーチャやストーリーの価値を具体化する一番の方法
    * ユーザーやステークホルダーに具体例を見せて「どう？」と聞いてみること
* ユーザーからフィーチャについて質問されたあなたの反応
    * ☓すぐに解決するべき問題の概念モデルを考え始める
        * 暗黙的な仮定など、正しい理解を妨げてしまう
        * 不適切なメンタルモデルを作ってしまったり、不正確な実装をしてしまったりするはめになる
* 問題を理解するには、ステークホルダーに具体例を出してもらうのが一番いい

* 路線のプロであるジルとの会話
    * You: 通勤ユーザーにとって駅から駅に移動するときの具体例を教えて？
    * ジル: パラマッタからタウンホールに行く、というのでいいかな
    * You: もっと詳しく！
    * ジル: まずはウエスタンラインに乗らないといけない。かなり本数の多い路線で、1時間あたり8本から16本はある。まあ時間によるけど。この路線を使う経路を考えるってことでいいかな。
    * You: 一つ以上の路線を使うような経路の具体例はない？
    * ジル: あるよ。エッピングからセントラルに向かうときは、エッピングラインからノーザンラインへ乗り換えないといけない。所要時間は27分から43分といったところかな。これらの路線ではだいたい2〜3分おきに電車が到着する。だから、それらの路線を使う経路で通勤してる人には、電車の出発時間と到着時間をかなり詳しく伝えるようにしないといけない。

* これらの例を読んだだけでも、いろいろとセンシティブなことがわかる
