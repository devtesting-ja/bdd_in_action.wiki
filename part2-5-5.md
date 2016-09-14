# 5.5 Organizing your scenarios using feature files and tags

実際のプロジェクトではシナリオが大量に増えることもあって、それを整理することが大切になる。
たとえばUI関連のシナリオとバッチ処理関連のシナリオをそれぞれ別々にまとめたりとか。
ここで扱うのはそういったこと。

## 5.5.1 The scenarios go in a feature file

シナリオの役割はフィーチャーを説明すること。同じフィーチャーに関するシナリオはひとつのファイルにまとめて、フィーチャーを表す名前にすることが多い（earning_points_from_flights.featureなど）。JBehaveの場合は拡張子 .story を使うようになっている。一方Gherkinベースのツールで使う拡張子は .feature だ。この章では、これらをフィーチャーファイルと呼ぶことにする。

第二章でみたとおり、シナリオはプロジェクトのソースコードの一部として、バージョン管理システムの配下におく。

図5.6はCucumber/Javaプロジェクトでよくあるパターン。図5.7はJBehaveのプロジェクトの例。

JBehaveが使う拡張子 .story は歴史的な経緯によるものだが、ちょっと誤解を招くかもしれない。
ストーリー単位で .story ファイルを用意するのはあまりよくない。
ストーリー単位ではなくフィーチャー単位にしておけば、意味のあるliving documentationを生成しやすい。

## 5.5.2 A feature file can contain one or more scenarios

ひとつのフィーチャーファイルには、そのフィーチャーが予期する振る舞いを表すすべてのexampleが含まれる。

## 5.5.3 Organizing the feature files

フィーチャーファイルの数が増えてきたら、それらをうまく取りまとめることが大切になる。図5.7みたいにサブディレクトリを作るのがいいだろう。
経験上、capability単位でサブディレクトリを用意するとうまく分類できる。

## 5.5.4 Annotating your scenarios with tags

サブディレクトリ以外にも、シナリオを分類できる方法があれば便利だ。
JBehaveにもGherkinにも、シナリオにタグをつける機能がある。

多くのプロジェクトでは、フィーチャーやユーザーストーリーの詳細をJIRAなどの課題管理システムで管理している。
フィーチャーやシナリオから、対応するissueに戻れるようになっていると便利だ。
JBehaveなら、Metaキーワードを使えばいい。

    Earning extra points from Frequent Flyer status

    Meta:
    @issue FF-123

    Scenario: Earning extra points on flights by Frequent Flyer status
    ...

Gherkinならもっとシンプルにできる。

    Feature: Earning extra points from Frequent Flyer status
      @issue FF-123
      Scenario Outline: Earning points on flights by Frequent Flyer status
      ...

タグは、複数の機能をまたがる関心事での分類にも便利だ。
たとえば「ウェブ関連のテスト」とか「実行に時間のかかるテスト」などの切り口でまとめることもできる。

    Feature: Earning extra points from Frequent Flyer status
      @issue FF-123
      @web @slow
      Scenario Outline: Earning points on flights by Frequent Flyer status
      ...

そうすれば、特定のタグのついたテストだけを実行したり、特定のタグのついたテストは実行しないようにしたりできる。

Cucumberでは、フックメソッドを書くこともできる。特定のタグがついたシナリオの実行前や実行後に動くようなメソッドだ。

タグをレポートティングツールとして使うこともできる（図5.8参照）。
Thucydidesでは、@tagや@tagsが使える。

    Logging on to the 'My Flying High' website

    Meta:
    @tag component:SSO

    Scenario: Logging on successfully
    ...

ここには名前と値のペアを指定できて、これがレポートに利用される。