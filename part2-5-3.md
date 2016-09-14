# 5.3 Using tables in scenarios

アプリケーションのコードと同じく、シナリオだって読みやすさや保守のしやすさを考えて書く必要がある。
でも「Given When Then」スタイルだけを使っていると、重複だらけの冗長なシナリオになってしまうこともある。
このセクションでは、テーブルを使ってそれを回避する方法を示す。

## 5.3.1 Using tables in individual steps

会員が他の会員にポイントを譲渡できるというフィーチャーに取り組んでいるとする。
ダニエルとマーティンはマイレージ会員。ポイントを使ってふたりで旅行に行こうとしている。
でもどちらも、自分のポイントだけを使ってチケットを買うには微妙に足りない。
マーティンのポイントをいくらかダニエルに渡せば、二人ぶんのフライトをダニエルのポイントで買えるようになる。

    Scenario: Transfer points between members
    Given Danielle's account has 100000 points and 800 status points
    And Martin's account has 50000 points and 50 status points
    When Martin transfers 40000 points to Danielle
    Then Martin should have 10000 points and 50 status points
    And Danielle should have 140000 points and 800 status points

このシナリオには大量の繰り返しがあって混乱してしまう。テーブルを使ってみよう。

    Scenario: Transfer points between existing members
    Given the following accounts:
      | owner    | points | status-points |
      | Danielle | 100000 | 800           |
      | Martin   | 50000  | 50            |
    When Martin transfers 40000 points to Danielle
    Then the accounts should be the following:
      | owner    | points | status-points |
      | Danielle | 140000 | 800           |
      | Martin   | 10000  | 50            |

GivenとThenのステップの直後から表を書き始める。値を区切るのパイプ文字だ。
カラムの見出しは便利だが、必須ではない。たとえば次のステップでは、値のリストを渡している。

    Then I should be able to upgrade to one of the following cabin classes:
      | Premium Economy |
      | Business        |

表形式のデータの埋め込みは、事前条件を表現したり期待する出力を表現したりするのによい方法だ。
しかし、シナリオ内で表形式のデータを使う方法はそれだけではない。もうひとつの方法を次で扱う。

## 5.3.2 Using tables of examples

ボーナスポイントを算出するフィーチャーを実装しているとする。サラとポールが5.1で議論してたやつ。
基本的な業務ルールはこんな感じだった。

* 一般メンバーは、フライトごとにベースポイントをもらえる
* シルバー会員は50%のボーナスポイント
* ゴールドメンバーは75%のボーナスポイント
* ゴールドメンバーはさらに、一回の旅行あたり最低でも1000ポイントが保証される

これらのルールを別々のシナリオで表すとこんな感じ。

    Scenario: A standard Frequent Flyer earns the base point value of a trip
    Given I am a Standard Frequent Flyer member
    When I fly on a flight that is worth 439 base points
    Then I should earn a total of 439 points

    Scenario: A Silver Frequent Flyer will earn a 50% status bonus
    Given I am a Silver Frequent Flyer member
    When I fly on a flight that is worth 439 base points
    Then I should earn a status bonus of 220 points
    And I should earn a total of 659 points

    Scenario: A Gold Frequent Flyer will earn a 75% status bonus
    Given I am a Gold Frequent Flyer member
    When I fly on a flight that is worth 2040 base points
    Then I should earn a status bonus of 1530 points
    And I should earn a total of 3570 points

    Scenario: A Gold Frequent Flyer benefits from a guaranteed minimum of 1000 points per trip
    Given I am a Gold Frequent Flyer member
    When I fly on a flight that is worth 439 base points
    Then I should have a guaranteed minimum of 1000 earned points per trip
    And I should earn a total of 1000 points

BDDでシナリオを書くときのコツは「less is more」。
ひとつのシナリオで、さまざまなケースをまとめたサンプルを表形式にまとめたほうが、より簡潔になることが多い。
JBehaveなら、さっきのシナリオはこんなふうに書ける。

    Scenario: Earning extra points on flights by Frequent Flyer status
    Given I am a <status> Frequent Flyer member
    When I fly on a flight that is worth <base> base points
    Then I should earn a status bonus of <bonus>
    And I should have guaranteed minimum earned points per trip of <minimum>
    And I should earn <total> points in all

    Examples:
      | status   | base | bonus | minimum | total |
      | Standard | 439  | 0     | 0       | 439   |
      | Silver   | 439  | 220   | 0       | 659   |
      | Gold     | 439  | 329   | 1000    | 1000  |
      | Gold     | 2040 | 1530  | 1000    | 3570  |

このようにしたら読みやすくなるし、足りないサンプルを発見しやすくもなる。
たとえば「ゴールド会員は最低保証があるけどシルバー会員はどうなの？」とか。
「シルバー会員の最低保証は500ポイント」ということがわかれば、そのサンプルを追加すればいい。
あとは、コメント用の列を追加してもかまわない。

    (略)
    Examples:
      | status   | base | bonus | minimum | total | notes
      | Standard | 439  | 0     | 0       | 439   |
      | Silver   | 148  | 74    | 500     | 500   | minimum points
      | Silver   | 439  | 220   | 500     | 659   | 50% bonus
      | Gold     | 439  | 329   | 1000    | 1000  | minimum points
      | Gold     | 2041 | 1531  | 1000    | 3572  | 75% bonus

Gherkinもだいたい同じ。Scenario Outlineキーワードを使うあたりがちょっと違う。

    Scenario Outline: Earning points on flights by Frequent Flyer status
    Given I am a <status> Frequent Flyer member
    When I fly on a flight that is worth <base> base points
    Then I should earn a status bonus of <bonus>
    And I should have guaranteed minimum earned points of <minimum>
    And I should earn <total> points in all
    Examples:
      | status   | base | bonus | minimum | total |
      | Standard | 439  | 0     | 0       | 439   |
      | Silver   | 148  | 74    | 500     | 500   |
      | Silver   | 439  | 220   | 500     | 659   |
      | Gold     | 439  | 329   | 1000    | 1000  |
      | Gold     | 2041 | 1531  | 1000    | 3572  |
