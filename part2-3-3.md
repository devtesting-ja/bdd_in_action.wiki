## 3.3 What do you want to achive? Start with a vision

* フィーチャーインジェクションの最初の手順は「バリューを捉える」だった
* もっと簡単な方法がある
    * プロジェクトの全体に関するビジョンがあれば、どんなバリューが提供できるようになるのか簡単に答えられる
* たとえ話
    * 自宅でDIYするために必要な電動ドリルを買いに行くことにした。いくらかかるのかわからなかったけど、手持ちのお金よりも多くは払いたくなかった。手持ちの赤い工具箱とマッチしそうだったので、赤いやつを買うことにした。あなたが世話焼きな人だったら、私を地元の工具店に連れて行って、店頭に並んでいるいろいろな電動ドリルを見せてくれただろう。だが、もう少し情報がないとあなたは私を満足させることはできない。たくさんのネジで大きなベッドを作ろうとしているなら、安価なコードレス電動ドリルで十分なのか、それとも、電動ねじ回しのほうがいいのか、ほかより少し重い製品だと逆に効率が悪くなってしまうのか。レンガを積んだガレージの壁に新しく棚をつけようとしているなら、いくつか替えのビットがついた強力なハンマードリルとスクリューアンカーが必要なのか。ガレージに電源差込口がないなら、より高価なコードレスモデルが必要なのか。
* 効率的に物事を終わらせるには、あなたの仕事の最終的な目的と、今やろうとしていることを理解しなければならない。
* 上で紹介したのは、チームが目標を明確に理解して協力すると、驚くほどうまくいく。問題を抱えた顧客に対してソリューションを提供するには、ビジネス目標を理解しなければならない。

#### Exercise 3.1

* 前提
    * 前の章で、路線ごとの時刻表をリアルタイムに提供するアプリケーションについて説明した
    * 路線バスの会社からも支援を得て、路線バスの時刻表も提供することになった
    * 路線バスの会社では、彼らが運賃の算出基準にしている時刻表を、紙媒体で毎月出している
    * 経営陣から、かれらが出してくれる支援に見合うだけのアプリケーションの開発を指示された
* 問題
    * 数行の文章で、このプロジェクトのビジネス目標を説明してみよう

### 3.1.1 The vision statement

* プロジェクトの目標を説明するには、vision statement を書いてみるとよい
* vision statement
    * プロジェクトに期待されている見返り
    * 達成すべき目標
    * これらを、簡潔で説得力のある文章で表したもの
* 関係者全員にとっての vision statement
    * プロジェクトの目的を理解するための道標になる
* チームメンバーにとっての vision statement
    * 達成したい目的を理解できる
    * 方向性を調整する助けになる
    * 目的を達成するために必要なところへ集中できるようになる
* TIPS
    * vision statement は分かりやすく、明確で、簡潔でなければならない
    * 数分で読んで完全に理解できるくら短くないといけない
    * チームにとって馴染みのある内容でないといけない
        * イテレーションの途中で要件が何度も変わるようだと、些細な詳細にこだわってしまうようになりがち
        * vision statement があれば、本来の目的を思い出せる

* よい vision statement
    * あったほうがいいこと
        * プロジェクトの達成すべき目的をちゃんと説明している
    * ないほうがいいこと
        * 目的を達成するための手段
        * どんなテクノロジーを使うべきなのか
        * 納期
        * システムを動かすためのプラットフォーム

* 従来型のプロジェクトにも同じように vision らしきものは存在する
    * executive management の人なら理解していて当然
    * 少なくとも聞いたことはあるはず
        * プロジェクトのビジネスバリューはどれほどのものなのか
        * 前に承認しなかったけどどうなったんだっけ

* executive management の仕事柄、彼らはプロジェクトの最終的な収益をとても気にしている
    * それなのに、期待している成果を開発チームにもわかるように説明してくれない

* ビジネスの投資対効果やプロジェクトのスコープを説明する正式な文書
    * 会社の規模が大きいほどよくある
    * vision らしきものが書いてある
    * 形式ばった、感情のない、定型的な文章
    * 社内のプロジェクト管理プロセスで必要だから、という理由だけで書かれている
    * プロジェクトが承認されたら、PMOのキャビネットに収納されてしまう
        * プロジェクトマネージャやPMOの管理する文書ということになっている
        * 開発チームには見せてもらえないことが多い
    * アジャイルな考え方における vision statement としては実質的に意味がない
        * 誰にも読まれない vision statement に何の意味があるんだろうか

### 3.3.2 Using vision statement template

* プロジェクトの vision statement は長文である必要はないし、冗長な文書にする必要もない
* プロジェクトで注力すべきことを簡潔に、1文か2文で表現できればよい
* [ジェフリー・ムーアのキャズム](http://www.amazon.co.jp/dp/4798137790/)に、よい vision statement のテンプレートが紹介されている。アジャイルコミュニティで教えてもらった

        FOR ＜target customer＞                              * プロダクトを購入するのは、あるいは、利益を得るのは誰なのか
        WHO ＜needs something＞                              * 購入したいと思わせるために何が必要なのか
        THE ＜product name＞ is a ＜product category＞       * 提案内容を正確に表現するとしたらどうなるのか
        THAT ＜key benefit, compelling reason to buy＞       * それのどこが優れているのか
        UNLIKE ＜primary competitive alternative＞           * 競合製品との差別化要因は何か
        OUR PRODUCT ＜statement of primary differentiation＞ * あなたのソリューションを採用する理由は何か

* Flying High’s Frequent Flyer 会員プログラムならこういうふうになるだろう

        FOR travellers
        WHO want to be rewarded for travelling with Flying High Airlines
        THE Flying High Frequent Flyer program IS A loyalty program
        THAT lets members easily and conveniently view and manage their accumulated
             points in real time, and spend their points for real purchases with
             unequaled ease.
        UNLIKE other airline Frequent Flyer programs,
        OUR PRODUCT lets members use their points easily for any sort of online or
                    brick-and-mortar purchase.

        旅行者は
        Flying High Arilinesを利用することによる見返りを求めている
        Flying High Frequent Flyer 会員プログラムはポイント制プログラムだ
        会員はこれまでに貯まったポイントを簡単に確認できるし、使用するのも簡単に、それもリアルタイムにできる。ポイントを使って何かを購入するのはこれまでにないくらい簡単になる
        他の航空会社のFrequent Flyer会員プログラムと違って
        私たちのプロダクトは既存のオンラインサービスよりも簡単にポイントを使用できるし、他の会社のポイントでは購入できないものも購入できる

WIP

