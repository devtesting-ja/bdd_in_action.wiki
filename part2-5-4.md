# 5.4 Expressive scenarios: patterns and anti-patterns

このセクションでは、シナリオの構造とか書き方ではなく、シナリオに何を書けばよいのかを考える。

## 5.4.1 Writing expressive Given steps

まずはGivenから。Givenの狙いは、できるだけすばやく、アプリケーションを適切な初期状態に持ち込むこと。
そのためにはショートカットをとってもかまわない。
ウェブアプリをテストするのなら、UXやアクションを模倣する必要がある。つまり、可能な限りウェブインターフェイス経由で行う必要がある。
でも、データベースにデータを用意する必要があるのなら、ウェブインターフェイスをバイパスして、バックエンドのサービスからデータベースを更新してもよい。

Givenステップは、他と同様に、ビジネスの意図を反映したものでなければいけない。技術的な実装とかではない。
たとえば、

    Given that an admin account is set up in the database
    And I am logged in as admin
    ...

これは、テストの準備方法の詳細を出してしまっている。こういうのは表に出してはいけない。
このレベルでの関心はビジネスコンテキスト、つまりユーザーがadoministratorロールでログインするということだ。
次のように書き換えるといい。

    Given I am logged in as an administrator
    ...

Givenステップには、事前条件をすべて含める必要がある。それ以上でもそれ以下でもいけない。
たとえば次のシナリオはちょっとあいまいだ。

    Given that Bill registers for online banking
    And that Bill opens the following accounts:
      account | type | balance
      123456 | savings | 1000
      123457 | current | 100
    When Bill logs in
    And Bill goes to the home page
    And Bill views his accounts
    Then Bill should see a list of his accounts:
      account | type | balance
      123456 | savings | 1000
      123457 | current | 100

何をテストしているのかがはっきりしない。ビルがログインできることをチェックしたいのか、それとも彼に見える口座情報の内容が大切なのか。
後者なら、このシナリオは次のように書き直すべき。

    Given that Bill is registered for online banking
    And that Bill has opened the following accounts:
      account | type | balance
      123456 | savings | 1000
      123457 | current | 100
    When Bill views his account summary
    Then Bill should see all of his accounts

事前条件は、ビルがオンラインバンキングに登録しており、二つの口座を持っているということ。
どこかで認証があるとしても、時自分の口座情報を見るにはログインが必要だと容易に推測できる。
事前条件は過去形で表す。そうしておくことで、これらのアクションが既に起こった後であることを明確にできる。
ビルが口座情報のページに移動する方法は、このテストで扱う本質からは外れるので、これも隠す。
これで、テスト対象のアクションは１行になった。ビジネス的なアクションをより正確に反映できている。

Thenもシンプルになった。事前条件で使った口座情報と同じものであると考えられるからだ。
これで、期待する出力に注力できるようになった。

## 5.4.2 Writing expressive When steps

Whenの狙いはテストしたいイベントやアクションを実行すること。Givenと同様、howではなくwhatを記述する。

たとえばこのシナリオは長ったらしいし、UI上のやり取りに立ち入りすぎている。
実装と密結合になってしまい、脆くて保守しづらい。
さらに、長くて読みにくいので、コミュニケーションの材料としてもよくない。

    Scenario: Register for online banking
    Given that Bill wants to register for online banking
    When he goes to the registration page
    And he enters 'Bill' in the first name field
    And he enters 'Smith' in the surname field
    And he enters 'bill@smith.com" in the email field
    And he enters '01/01/1980' in the date of birth field
    And he enters '1 George street' in the street field
    And he enters 'Sydney' in the city field
    And he enters '2000' in the post code field
    And he clicks on submit
    Then his application should be created in a pending state
    And he should be sent a PDF contract to sign by email

「登録ページのどの項目に何を入力する」とか、ほんとうに必要？
これはオンライン登録のテストであって、UIのテストではない。
このあたりは上位レベルのステップとしてまとめてしまおう。

    Scenario: Register for online banking
    Given that Bill wants to register for online banking with the following details:
      first-name|surname|email         |dob       |street|city  | postcode
      Bill      |Smith  |bill@smith.com|01/01/1980| ...  |Sydney| 2000
    When he submits his application online
    Then his application should be created in a pending state
    And he should be sent a PDF contract to sign by email

入力すべき項目をテーブルにまとめることで、UIは気にせず登録プロセスに注目できるようになった。

しかしここで、新たな疑問が発生する。「このへんの項目って、本当に必要なの？」
このシナリオにおいて、各項目に入力する内容に深い意味はない。
もっとシンプルにできるのではないだろうか。

    Scenario: Register for online banking
    Given that Bill wants to register for online banking
    When he submits his application online
    Then his application should be created in a pending state
    And he should be sent a PDF contract to sign by email

これで、本来のアクションにより注目できるようになった。

## 5.4.3 Writing expressive Then steps

Thenには、そのテストで期待する出力を書く。

BDD初心者が陥りがちなアンチパターンが、WhenとThenの混同。
よくできたシナリオは、ひとつのアクションだけをテストするようになっている。
が、なれない人はこんなシナリオを書いてしまいがちだ。

    Scenario: Updating my account address
    Given I am logged in as a bank client
    Then I should see the home page
    When I select the 'accounts' menu
    Then I should see the 'Accounts' page
    And I should see a list of accounts
    When I click on 'Edit'
    Then I should see 'Account Details'
    When I type '100 Main Street' into the street
    And I type 'Armidale' into the city
    And I type 'Update'
    Then I should see the updated account details on the account summary page

これは、振る舞いの説明というよりは単なるテストスクリプトだ。
実装と密結合になってしまっている。

UIまわりの詳細をカットしてしまえば、こんなふうにできる。

    Given I am registered with online banking
    When I update my address details
    Then the updated details should be visible in the account summary

## 5.4.4 Providing background and context

ひとつのステップから複数のシナリオを書くときにも重複が発生しがち。
たとえば「マイレージ会員はサイトにログインできて、獲得ポイントを確認したりフライトを予約したりできる」といったパターン。
次に示すのはGherkinでの例。

    Feature: Logging on to the 'My Flying High' website
      Frequent Flyer members can register on the 'My Flying High' website
      using their Frequent Flyer number and a password that they provide

      Scenario: Logging on successfully
        Given Martin is a Frequent Flyer member
        And Martin has registered online with a password of 'secret'
        When Martin logs on with password 'secret'
        Then he should be given access to the site

      Scenario: Logging on with an incorrect password
        Given Martin is a Frequent Flyer member
        And Martin has registered online with a password of 'secret'
        When Martin logs on with password 'wrong'
        Then he should be informed that his password was incorrect

      Scenario: Logging on with an expired account
        Given Martin is a Frequent Flyer member
        And Martin has registered online with a password of 'secret'
        But the account has expired
        When Martin logs on with password 'secret'
        Then he should be informed that his account has expired
        And he should be invited to renew his account

Gherkinでは、こんな状況を回避するためにBackgroundキーワードを使える。

    Feature: Logging on to the 'My Flying High' website
      Frequent Flyer members can register on the 'My Flying High' website
      using their Frequent Flyer number and a password that they provide

      Background: Martin is registered on the site
        Given Martin is a Frequent Flyer member
        And Martin has registered online with a password of 'secret'

      Scenario: Logging on successfully
        When Martin logs on with password 'secret'
        Then he should be given access to the site

      Scenario: Logging on with an incorrect password
        When Martin logs on with password 'wrong'
        Then he should be informed that his password was incorrect

      Scenario: Logging on with an expired account
        Given the account has expired
        When Martin logs on with password 'secret'
        Then he should be informed that his account has expired
        And he should be invited to renew his account

JBehaveで同じようなことをしたければGivenStoriesキーワードが使えるが、ちょっと面倒だ。
このキーワードは、各シナリオの実行前あるいは実行後に、任意の「*.story」ファイル内のシナリオを実行する。

ここではまず、次のような内容のファイル Martin_has_registered.story を用意する。

    Scenario: Registering for the site
    Given Martin is a Frequent Flyer member
    And Martin has registered online with a password of 'secret'

そして、メインのファイルからこれを参照するように書き換える。

    Logging on to the 'My Flying High' website

    Scenario: Logging on successfully
    GivenStories: Martin_has_registered.story
    When Martin logs on with password 'secret'
    Then he should be given access to the site

    Scenario: Logging on with an incorrect password
    GivenStories: Martin_has_registered.story
    When Martin logs on with password 'wrong'
    Then he should be informed that his password was incorrect

    Scenario: Logging on with an expired account
    GivenStories: Martin_has_registered.story
    Given the account has expired
    When Martin logs on with password 'secret'
    Then he should be informed that his account has expired
    And he should be invited to renew his account

## 5.4.5 Avoid dependencies between scenarios

同じフィーチャーファイル内にあるシナリオであっても、それぞれが単独で動くようにしなければいけない。
別のシナリオを実行してからでないと実行できないとか、そんな依存関係があってはだめ。

たとえば、eコマースサイトのシナリオをこんなふうに書いたとしよう。

    Scenario: Adding an item to the cart
      Given I select 'BDD in Action'
      When I add it to the cart
      Then my cart should contain one copy of 'BDD in Action'

    Scenario: Purchasing items in my cart
      Given I am ready to order
      When I pay for the items in my cart
      Then I should be sent a copy of 'BDD in Action'

これはいろんな意味でだめ。

まず、二番目のシナリオは最初のシナリオを実行した直後の状態でないと動かない。
テスティングフレームワークはシナリオごとに環境を初期化するので、二番目のシナリオを実行するときにはカートが空になっているだろう。
さらに、これらのシナリオが上から下へ順番に実行されるとも限らない。

もうひとつの問題は、各シナリオの粒度が細かすぎること。あまりに細かすぎて、全体としての目的を見失ってしまう恐れがある。
よい受け入れ条件とは、ビジネス上の目的をきちんととらえたものであって、それをどのように実現するかをとらえたものではない。

こんなふうにしてみよう。

    Scenario: Buying an item
      Given I am looking for a good book to read
      When I purchase a copy of 'BDD in Action'
      Then I should be sent my copy by specially trained environmentally
      friendly courier pigeon

何を実装すべきなのかがよりわかりやすくなった。
