---
title: エキスパート・ジェネラリスト
original_page_name: expert-generalist.html
tags: [technical leadership, team organization, collaboration, article]
---

<!-- _As computer systems get more sophisticated we've seen a growing trend to value deep specialists. But we've found that our most effective colleagues have a skill in spanning many specialties. We are thus starting to explicitly recognize this as a first-class skill of “Expert Generalist”. We can identify the key characteristics of people with this skill - and thus recruit and promote based on it. We have started to design workshops to train this skill, which is one we think becomes more valuable with arrival of LLMs and similar AI tools into our profession._ -->

コンピュータシステムが高度になるにつれて、深い専門性を持つスペシャリストを重んじる傾向が強まってきた。しかし私たちの見るところ、最も成果を上げる同僚たちは、多くの専門分野にまたがる力を持っている。そこで私たちは、この力を「エキスパート・ジェネラリスト」と呼び、専門分野のスキルと同格に扱うべき第一級のスキルとして明示的に認め始めている。このスキルを持つ人の主な特性は見分けることができ、したがってそれに基づいて採用や昇進を決めることもできる。このスキルを鍛えるワークショップの設計にも取りかかった。LLMをはじめとするAIツールがこの職業に入ってきたことで、このスキルの価値はさらに高まると私たちは考えている。
{: style="font-style: italic; color: #666;"}

<!-- 02 July 2025 -->

---

<!-- [![Photo of Unmesh Joshi](https://martinfowler.com/articles/patterns-of-distributed-systems/index/uj.jpg)](https://twitter.com/unmeshjoshi) -->

[![Unmesh Joshiの写真](https://martinfowler.com/articles/patterns-of-distributed-systems/index/uj.jpg){: width="80"}](https://twitter.com/unmeshjoshi)

[ウンメシュ・ジョシ（Unmesh Joshi）](https://twitter.com/unmeshjoshi)

<!-- I am a software enthusiast who still feels a spark of joy every time my tests turn green. By day I run the unofficial Office of Developer Happiness—crafting code, diagrams, and deep dives that put open-source projects under a patterns microscope. Those close-up views surface hidden design lessons, adding a little extra happiness to every developer's day. -->

ソフトウェアが好きで、テストが緑に変わるたびに今でも小さな喜びを感じる。本業では、非公式の「開発者幸福推進室」を運営している。オープンソースのプロジェクトをパターンという顕微鏡の下に置き、コードや図や掘り下げた解説を作っている。そうして間近に見ると、隠れた設計上の教訓が浮かび上がり、開発者の毎日に少しだけ幸せを足してくれる。
{: style="font-size: 90%;"}

<!-- [![Photo of Gitanjali Venkatraman](https://martinfowler.com/articles/expert-generalist/gitanjali.jpg)](https://www.linkedin.com/in/gitanjalivenkatraman/) -->

[![Gitanjali Venkatramanの写真](https://martinfowler.com/articles/expert-generalist/gitanjali.jpg){: width="80"}](https://www.linkedin.com/in/gitanjalivenkatraman/)

[ギタンジャリ・ヴェンカトラマン（Gitanjali Venkatraman）](https://www.linkedin.com/in/gitanjalivenkatraman/)

<!-- I am a technologist and have done over a decade of software delivery with a focus on product definition. Software impacts people — and people develop different equations to software and tech with varying degrees of alienation or attachment. With pictures and words, I now want to make the world of software more approachable by exploring its back story and giving it a place in our present. -->

技術者として、製品の定義を中心に、ソフトウェアを作って届ける仕事に10年以上携わってきた。ソフトウェアは人に影響を与える。ソフトウェアや技術に疎外感を抱く人もいれば、愛着を感じる人もいて、その関わり方は人それぞれである。いまは、絵と言葉でソフトウェアの来歴を探り、それを私たちの現在の中に位置づけることで、ソフトウェアの世界をもっと身近なものにしたいと考えている。
{: style="font-size: 90%;"}

<!-- [![Photo of Martin Fowler](https://martinfowler.com/mf.jpg)](https://martinfowler.com/) -->

[![Martin Fowlerの写真](https://martinfowler.com/mf.jpg){: width="80"}](https://martinfowler.com/)

[マーチン・ファウラー（Martin Fowler）](https://martinfowler.com/)

<!-- When I began in software in the 1980s I was dismissed as an “object guy” by database folks and as a “data modeler” by object folks. I've since been dismissed as a “patterns guy”, “agile guy”, “architecture guy”, “java guy”, “ruby guy”, and “anti-architect guy”. I'm now a past-it gray-beard surviving on drinking the intellectual blood of my younger colleagues. It's tasty. -->

1980年代にソフトウェアの仕事を始めたころは、データベースの人たちからは「オブジェクト屋」として、オブジェクトの人たちからは「データモデラー」として片づけられた。それ以来、「パターン屋」「アジャイル屋」「アーキテクチャ屋」「Java屋」「Ruby屋」「反アーキテクト屋」として片づけられてきた。今では盛りを過ぎた白髭の年寄りで、若い同僚たちの知的な生き血をすすって生き延びている。これがなかなか美味い。
{: style="font-size: 90%;"}

<!-- [technical leadership](https://martinfowler.com/tags/technical%20leadership.html) -->

<!-- [team organization](https://martinfowler.com/tags/team%20organization.html) -->

<!-- [collaboration](https://martinfowler.com/tags/collaboration.html) -->

<!-- Contents -->

**目次**

<!-- TOC -->
- [エキスパート・ジェネラリストの特性](#エキスパートジェネラリストの特性)
    - [好奇心](#好奇心)
    - [協働性](#協働性)
    - [顧客志向](#顧客志向)
    - [基礎知識の重視](#基礎知識の重視)
    - [ジェネラリストとスペシャリストのスキルの組み合わせ](#ジェネラリストとスペシャリストのスキルの組み合わせ)
    - [関連領域への共感](#関連領域への共感)
- [エキスパート・ジェネラリストの評価](#エキスパートジェネラリストの評価)
    - [採用](#採用)
    - [キャリアの進展](#キャリアの進展)
- [エキスパート・ジェネラリストの育成](#エキスパートジェネラリストの育成)
    - [ツールから基礎へ](#ツールから基礎へ)
    - [ワークショップの例：サイロを壊し、協力関係を築く](#ワークショップの例サイロを壊し協力関係を築く)
    - [ワークショップの構成：ミニチュアを作る](#ワークショップの構成ミニチュアを作る)
- [エキスパート・ジェネラリストにもスペシャリストは必要](#エキスパートジェネラリストにもスペシャリストは必要)
- [LLM時代のエキスパート・ジェネラリスト](#llm時代のエキスパートジェネラリスト)
- [組織がエキスパート・ジェネラリストを必要とする理由](#組織がエキスパートジェネラリストを必要とする理由)
- [まとめ](#まとめ)
<!-- /TOC -->

---

<!-- Writing a sophisticated computer program often requires a lot of detailed knowledge. If we do this in Java, we need to know the syntax of the language, the wide range of libraries available to assist us in the work, the various tools required to verify and build our programs. If we do this in Python instead, we are faced with a different syntax, libraries that are named and work differently, a whole other ecosystem to build and run our work. -->

高度なコンピュータプログラムを書くには、細かな知識が大量に必要になることが多い。Javaで書くなら、言語の構文、作業を助けてくれる幅広いライブラリ、プログラムを検証してビルドするのに要るさまざまなツールを知っていなければならない。代わりにPythonで書くなら、構文は違い、ライブラリは名前も動き方も違い、作ったものをビルドして動かすためのエコシステムもまったく別物になる。

<!-- Faced with these details, a natural response is to recruit people who are knowledgeable about a specific ecosystem. Thus we see job descriptions that say “at least three years of Java”, or even deeper requirements for subsets of that community, with experience in specific tools. What use is a skilled Python programmer to such a team? -->

こうした細部を前にすると、特定のエコシステムに詳しい人を採用しようとするのは自然な反応である。だから「Java経験3年以上」と書かれた求人票を目にするし、さらにそのコミュニティの一部に絞り、特定のツールの経験まで求める求人票もある。そうしたチームにとって、腕のいいPythonプログラマーに何の使い道があるだろうか。

<!-- We've always felt that such desires are wrong-headed. The characteristics that we've observed separating effective software developers from the chaff aren't things that depend on the specifics of tooling. We rather appreciate such things as: the knowledge of core concepts and patterns of programming, a knack for decomposing complex work-items into small, testable pieces, and the ability to collaborate with both other programmers and those who will benefit from the software. -->

こうした望みは見当違いだと、私たちはずっと感じてきた。私たちが見てきた限り、有能なソフトウェア開発者とそうでない者とを分ける特徴は、ツールの細部に左右されるものではない。私たちがむしろ高く評価するのは、プログラミングの中核となる概念とパターンの知識、複雑な作業項目をテストできる小さな単位に分解するこつ、そして他のプログラマーとも、そのソフトウェアの恩恵を受ける人たちとも協働できる力といったものである。

<!-- Throw such a Python programmer into a Java team, and we'd expect them to prosper. Sure they would ask a lot of questions about the new language and libraries, we'd hear a lot of “how do you do this here?” But such questions are quickly answered, and the impediments of Java-ignorance soon wither away. -->

そんなPythonプログラマーをJavaのチームに放り込んでも、私たちはその人が活躍すると予想する。もちろん、新しい言語やライブラリについてたくさん質問はするだろうし、「ここではこれをどうやるの？」という声を何度も聞くことになるだろう。しかしそうした質問にはすぐ答えが出るし、Javaを知らないことによる妨げはやがて消えていく。

<!-- An experienced Pythonista who understands the core patterns and practices of software development can be a productive member of a team building software in Java. Knowing how to handle snakes can be surprisingly handy. -->

<figure style="text-align: center; color: #555; font-style: italic;">
<img src="https://martinfowler.com/articles/expert-generalist/PythonInJavaShop.png" alt="" style="margin: 0 auto;">
<figcaption>ソフトウェア開発の中核となるパターンと実践を理解している経験豊かなPython使いは、Javaでソフトウェアを作るチームでも生産的な一員になれる。蛇の扱い方を心得ていると、意外なところで役に立つものだ。</figcaption>
</figure>

<!-- This echoes a long debate about the relative value of specialists and generalists. Specialists are seen as people with a deep skill in a specific subject, while generalists have broad but shallow skills. A dissatisfaction with that dichotomy led to the idea of “T-shaped people”: folks that combine deep knowledge in one topic, with a broad but shallow knowledge of many other topics. We've seen many such people quickly grow other deep legs, which doesn't do much for the “T-shape” name (as we'll discuss below), but otherwise leads to success. Often experience of a different environment leads to trying things that seem innovative in a new home. Folks that only work in a single technological neighborhood are at the constant risk of locking themselves into a knowledge silo, unaware of many tools that could help them in their work. -->

これは、スペシャリストとジェネラリストのどちらに価値があるかという長年の議論と重なる。スペシャリストは特定の分野に深いスキルを持つ人、ジェネラリストは広く浅いスキルを持つ人とみなされる。この二分法への不満から、「T型人材」という考え方が生まれた。1つの分野の深い知識と、ほかの多くの分野の広く浅い知識とを兼ね備えた人のことである。そうした人の多くが、ほかの分野でもすぐに専門性を深め、深い脚を何本も伸ばしていくのを、私たちは見てきた。これは「T型」という名前にとってはあまり都合がよくないが（後で述べる）、それ以外の点では成功につながる。別の環境での経験が、新しい居場所では革新的に見える試みにつながることも多い。1つの技術の界隈だけで働く人は、知識のサイロに自分を閉じ込める危険を常に抱えている。そうなると、仕事の助けになるはずの多くのツールに気づかないままになる。

<!-- This ability goes beyond just developer skills. We've seen our best business analysts gain deep skills in a couple of domains, but use their generalist skills to rapidly understand and contribute in new domains. Developers and User Experience folks often step outside “their lanes” to contribute widely in getting work done. We've seen this capability be an essential quality in our best colleagues, to the degree that its importance is something we've taken for granted. -->

この能力は開発者のスキルにとどまらない。私たちの最も優れたビジネスアナリストは、いくつかの業務分野で深いスキルを身につけつつ、ジェネラリストとしてのスキルを使って新しい業務分野をすばやく理解し、貢献している。開発者やユーザー体験の担当者は、仕事をやり遂げるために、しばしば「自分の持ち場」の外へ出て幅広く貢献する。この能力は最も優れた同僚たちに欠かせない資質であり、私たちはその重要性を当たり前のものと思ってきたほどである。

<!-- But increasingly we see the software industry push for increasing, narrower specialization. -->

ところが、ソフトウェア業界はますます細かく狭い専門化へと向かう圧力を強めている。

<!-- So over the last year or so we have started to resist this industry-wide push for narrow skills, by calling out this quality, which we call an **Expert Generalist**. Why did we use the word “expert”? There are two sides to real expertise. The first is the familiar depth: a detailed command of one domain's inner workings. The second, crucial in our fast-moving field is the ability to learn quickly, spot the fundamentals that run beneath shifting tools and trends, and apply them wherever we land. As an example from software teams, developers who roam across languages, architectures, and problem spaces may seem like “jack-of-all-trades, master-of-none,” yet repeated dives below surface differences help them develop durable, principle-level mastery. Over time these generalists can dissect unfamiliar challenges, spot first-principles patterns, and make confident design decisions with the assurance of a specialist - and faster. Being such a generalist is itself a sophisticated expertise. -->

そこで私たちはこの1年ほど、この資質を名指しすることで、業界全体に広がる狭いスキルへの圧力に抗い始めた。この資質を**エキスパート・ジェネラリスト**と呼んでいる。なぜ「エキスパート」という語を使ったのか。本当の専門性には2つの面がある。1つ目はおなじみの深さで、1つの領域の内部の仕組みに細部まで精通していることである。2つ目は、変化の速いこの分野で決定的に重要なもので、すばやく学び、移り変わるツールや流行の下に流れる基礎を見抜き、どこに降り立ってもそれを応用できる力である。ソフトウェアチームの例を挙げれば、言語、アーキテクチャ、問題領域を渡り歩く開発者は「器用貧乏」に見えるかもしれない。しかし表面の違いの下へ繰り返し潜ることで、彼らは時がたっても通用する原理を深く身につける。時間がたつと、こうしたジェネラリストは見慣れない課題を分解し、第一原理に根ざしたパターンを見抜き、スペシャリストと同じ確信をもって、しかもより速く設計の判断を下せるようになる。そのようなジェネラリストであること自体が、高度な専門性なのである。

<!-- We've long noticed that not just anyone succeeds as an Expert Generalist, but once we understand the traits that are key for such Expert Generalists, organizations can shape learning programs, hiring filters, and career paths that deliberately develop them. Indeed our hiring and career progression at Thoughtworks has been cultivating this skill for over two decades, but doing so informally. We think the industry needs to change gears, and treat Expert Generalist as a first-class skill in its own right: something we name, assess, and train for. (But beware, we find many Expert Generalists, including at least one author of this article, cringe at the word “expert”.) -->

誰もがエキスパート・ジェネラリストとして成功するわけではないことには、以前から気づいていた。しかし、エキスパート・ジェネラリストにとって鍵となる特性をいったん理解すれば、組織はそうした人を意図して育てる学習プログラム、採用の選考基準、キャリアパスを形づくることができる。実際、Thoughtworksでの採用とキャリアの進展は20年以上にわたってこのスキルを育ててきたが、それは非公式なやり方だった。業界はやり方を切り替え、エキスパート・ジェネラリストをそれ自体として第一級のスキル、つまり名前を付け、評価し、鍛える対象として扱う必要があると私たちは考える。（ただし注意してほしい。この記事の著者の少なくとも1人を含め、多くのエキスパート・ジェネラリストは「エキスパート」という言葉にむずがゆさを覚える。）

<!-- ## The Characteristics of an Expert Generalist -->

## エキスパート・ジェネラリストの特性

<!-- When we've observed Expert Generalists, there are certain attributes that stand out. -->

エキスパート・ジェネラリストを観察していると、際立って目につく特性がいくつかある。

<!-- ### Curiosity -->

### 好奇心

<!-- Expert Generalists display a lot of curiosity. When confronted with a new technology or domain, their default reaction is to want to discover more about it, to see how it can be used effectively. They are quite happy to spend time just exploring the new topic area, building up some familiarity before using it in action. For most, learning new topics is a pleasure in itself, whether or not it's immediately applicable to their work. -->

エキスパート・ジェネラリストは強い好奇心を示す。新しい技術や領域に出会ったとき、彼らがまず示す反応は、それについてもっと知り、どうすれば効果的に使えるかを確かめたいというものである。実際に使う前に、新しい分野をただ探索して慣れておくことに時間を使うのを、彼らはまったく苦にしない。彼らの多くにとって、新しいことを学ぶのはそれ自体が楽しみであり、すぐに仕事に役立つかどうかは関係がない。

<!-- Expert generalists are full of curiosity -->

<figure style="text-align: center; color: #555; font-style: italic;">
<img src="https://martinfowler.com/articles/expert-generalist/curiosity.png" alt="" style="margin: 0 auto;" width="360">
<figcaption>エキスパート・ジェネラリストは好奇心にあふれている</figcaption>
</figure>

<!-- This characteristic is noticeable when Expert Generalists get an answer to a question. Rather than just typing in some code from Stack Overflow, an Expert Generalist's curiosity usually motivates them to ensure they understand the answer, taking the opportunity to expand their knowledge, and check that the answer they got is appropriate. It's also present when asking a question. There is an art to asking questions that elicit deeper answers without leading the witness. -->

この特性は、エキスパート・ジェネラリストが質問への答えを得たときに目立つ。Stack Overflowのコードをただ打ち込むのではなく、エキスパート・ジェネラリストはたいてい好奇心に動かされて答えを確実に理解しようとし、それを機会に知識を広げ、得た答えが適切かどうかを確かめる。この特性は質問するときにも表れる。誘導尋問にならずに、より深い答えを引き出す質問をするには、一種の技がいる。

<!-- ### Collaborativeness -->

### 協働性

<!-- Learning about a new topic area may require reading, watching videos, and prototyping. But we see the greatest aid here is another vital characteristic: collaborativeness. A wise Expert Generalist knows that they can never really learn about most of the things they run into. Their T-shape will grow several legs, but never enough to span all the things they need to know, let alone want to know. Working with people who do have those deeper skills is essential to being effective in new domains. -->

新しい分野について学ぶには、読んだり、動画を見たり、試作したりする必要があるかもしれない。しかし私たちが最大の助けだと考えるのは、もう1つの欠かせない特性、協働性である。賢明なエキスパート・ジェネラリストは、自分が出会うものの大半について、本当に学び尽くすことは決してできないと知っている。彼らのT型の脚は何本か伸びるだろうが、知らなければならないことすべてにわたるほどにはならないし、知りたいことすべてとなればなおさらである。新しい領域で成果を上げるには、そうした深いスキルを実際に持つ人たちと一緒に働くことが欠かせない。

<!-- Working with an otherly-skilled worker allows the generalist to contribute while the skilled collaborator spots more effective paths that only a specialist would know. The generalist appreciates these corrections, learning from them. Learning involves both knowing more about the new domain, but also learning to differentiate between areas where the generalist can do primary contributions and areas where the generalist needs help from the specialist. We notice Expert Generalists are never afraid to ask for help, they know there is much they are ignorant of, and are eager to involve those who can navigate through those areas. -->

異なるスキルを持つ人と一緒に働けば、ジェネラリストが貢献するあいだに、スキルを持つ協働者はスペシャリストにしか分からない、もっと効果的な道筋を見つけてくれる。ジェネラリストはこうした指摘をありがたく受け止め、そこから学ぶ。ここでの学びには、新しい領域についてより多く知ることだけでなく、ジェネラリストが主として貢献できる部分と、スペシャリストの助けが要る部分とを見分けられるようになることも含まれる。エキスパート・ジェネラリストは助けを求めることを決して恐れない。自分が知らないことはたくさんあると分かっていて、そうした部分を切り抜けられる人を進んで巻き込む。

<!-- We can never know every topic, so we collaborate with experts. -->

<figure style="text-align: center; color: #555; font-style: italic;">
<img src="https://martinfowler.com/articles/expert-generalist/Collaborate%20with%20Stones.png" alt="" style="margin: 0 auto;" width="360">
<figcaption>私たちはあらゆる分野を知ることはできないので、専門家と協働する。</figcaption>
</figure>

<!-- An effective combination of collaborative curiosity requires humility. Often when encountering new domains we see things that don't seem to make sense. Effective generalists react to that by first understanding why this odd behavior is the way it is, because there's usually a reason, indeed a good reason considering its context. Sometimes, that reason is no longer valid, or was missing an important consideration in the first place. In that situation a newcomer can add considerable value by questioning the orthodoxy. But at other times the reason was, and is still valid - at least to some extent. Humility encourages the Expert Generalist to not leap into challenging things until they are sure they understand the full context. -->

好奇心を協働とうまく組み合わせるには、謙虚さが要る。新しい領域に出会うと、筋が通らないように見えるものによく出くわす。成果を上げるジェネラリストはそれに対して、まずその奇妙なふるまいがなぜそうなっているのかを理解しようとする。たいていは理由があり、その状況を考えれば、むしろもっともな理由であるからだ。その理由がもう成り立たなくなっていることもあれば、そもそも重要な考慮が抜けていたこともある。そうした場合、新参者は定説を問い直すことで大きな価値をもたらせる。しかし別の場合には、その理由は当時も今も、少なくともある程度は成り立っている。謙虚さがあるから、エキスパート・ジェネラリストは、文脈全体を理解したと確信するまで、物事に異を唱えることに飛びつかない。

<!-- This humility extends to recognizing the different trade-offs we see across architectures. An architecture designed to support large volumes of simple transactions will differ from one designed to handle a few complex interactions. Expert Generalists are comfortable in a world where different trade-offs make sense in different circumstances, usually because their travels have exposed them to these differences. -->

この謙虚さは、アーキテクチャによって異なるトレードオフがあると認めることにも及ぶ。単純なトランザクションを大量にさばくよう設計されたアーキテクチャは、少数の複雑なやりとりを扱うよう設計されたものとは異なる。エキスパート・ジェネラリストは、状況が違えば筋の通るトレードオフも違うという世界に居心地のよさを感じている。たいていは、さまざまな場を渡り歩くうちにこうした違いに触れてきたからである。

<!-- ### Customer Focus -->

### 顧客志向

<!-- This curiosity and eagerness to collaborate with people with different skills does raise a danger. Someone driven by curiosity can chase every shiny object. This is where the characteristic of customer-focus comes into play. We are often impressed with how an Expert Generalist takes each unfamiliar technology and questions how it helps the customer. We are fans of Kathy Sierra's notion that our purpose as software developers is to [help our customers become “badass”](https://www.amazon.com/gp/product/1491919019/ref=as_li_tl?ie=UTF8&camp=1789&creative=9325&creativeASIN=1491919019&linkCode=as2&tag=martinfowlerc-20) at what they do. -->

この好奇心と、異なるスキルを持つ人と協働しようとする意欲には、危うさも伴う。好奇心に突き動かされる人は、光るものを片っ端から追いかけかねない。そこで効いてくるのが、顧客志向という特性である。エキスパート・ジェネラリストが見慣れない技術の一つひとつについて、それが顧客にどう役立つのかを問うさまに、私たちはしばしば感心する。ソフトウェア開発者としての私たちの目的は、顧客が自分の取り組むことで[「凄腕（badass）」になれるよう助けること](https://www.amazon.com/gp/product/1491919019/ref=as_li_tl?ie=UTF8&camp=1789&creative=9325&creativeASIN=1491919019&linkCode=as2&tag=martinfowlerc-20)<sup id="tnref1"><a href="#tn1">訳注1</a></sup>だという、キャシー・シエラ（Kathy Sierra）の考え方を私たちは支持している。

<!-- Without a focus, unbounded curiosity just leads to tears. -->

<figure style="text-align: center; color: #555; font-style: italic;">
<img src="https://martinfowler.com/articles/expert-generalist/curious-no-focus.png" alt="" style="margin: 0 auto;" width="360">
<figcaption>焦点がなければ、際限のない好奇心は涙に終わるだけである。</figcaption>
</figure>

<!-- Customer-focus is the necessary lens to focus curiosity. Expert generalists prioritize their attention on the things that will help them help their users to excel. This encourages learning about what their customers do, and how they can improve their work. It focuses attention on technologies that contribute to building those things. Customer-focus energizes collaboration, encouraging the exchange of information between customer and technologist, and allowing the Expert Generalist to coordinate other technologists towards enabling the customers' excellence. -->

顧客志向は、好奇心の焦点を合わせるのに欠かせないレンズである。エキスパート・ジェネラリストは、利用者がよりよい成果を上げるのを助けるには何が役立つかを、優先して考える。そのため、顧客が何をしているのか、顧客の仕事をどう改善できるのかを学ぶよう促される。また、そうしたものを作るのに役立つ技術へと注意が向く。顧客志向は協働にも活力を与える。顧客と技術者のあいだの情報のやりとりを促し、エキスパート・ジェネラリストがほかの技術者をまとめて、顧客が卓越した成果を上げられるよう導くことを可能にする。

<!-- ### Favor Fundamental Knowledge -->

### 基礎知識の重視

<!-- Software development is a vast field, where nobody can know everything, or even a reasonable fraction of everything, so we all need to prioritize what topics we learn. Expert Generalists favor fundamental knowledge, that doesn't become outdated with changes when platforms update. These are often expressed as patterns or principles. Such knowledge tends to age slowly, and is applicable when folks move into new environments. For example the basic moves of refactoring are the same whatever language you are programming, the core patterns of distributed systems reappear regularly (and it's no coincidence that's why we wrote books on those topics - we like book sales that last for many years). -->

ソフトウェア開発は広大な分野で、誰もすべてを知ることはできないし、すべてのうちのそれなりの割合を知ることさえできない。だから誰もが、どの話題を学ぶかに優先順位を付けなければならない。エキスパート・ジェネラリストは、プラットフォームが更新されても古びない基礎知識を重んじる。こうした知識は、パターンや原則として表されることが多い。この種の知識はゆっくりとしか古びず、新しい環境に移っても応用できる。たとえばリファクタリングの基本の手は、どの言語でプログラムを書いていても同じであり、分散システムの中核となるパターンは繰り返し現れる（私たちがそうした題材の本を書いたのも偶然ではない。何年も売れ続ける本が好きなのだ）。

<!-- Novices entering a new field see a tangle of concepts, but Expert Generalists recognize patterns from elsewhere. -->

<figure style="text-align: center; color: #555; font-style: italic;">
<img src="https://martinfowler.com/articles/expert-generalist/untangle.png" alt="" style="margin: 0 auto;" width="360">
<figcaption>新しい分野に入った初心者には、概念がもつれ合っているように見える。しかしエキスパート・ジェネラリストは、ほかで見たパターンをそこに見て取る。</figcaption>
</figure>

<!-- ### Blend of Generalist and Specialist Skills -->

### ジェネラリストとスペシャリストのスキルの組み合わせ

<!-- Thus generalists often have deep knowledge of fundamentals, and we usually see them have deep knowledge of a few other topics too. They combine a broad general skill with several areas of deeper knowledge, usually acquired as it's necessary for products they've worked on, coupled with the curiosity to dig into things that puzzle most people. These deeper areas may not be relevant to every engagement they work on, but is a signal for their acumen and curiosity. We've learned to be suspicious of people who present as a generalist yet don't have a few deep specialties. -->

このように、ジェネラリストは基礎について深い知識を持っていることが多く、たいていはほかのいくつかの分野についても深い知識を持っている。彼らは幅広く応用の利くスキルに加え、いくつかの分野で深い知識を持っている。深い知識は、たいてい関わった製品で必要になって身につけたものであり、そこに、多くの人が首をかしげるようなことを掘り下げる好奇心が加わっている。こうした深い分野は、彼らが携わるすべての案件に関係するとは限らないが、彼らの鋭さと好奇心を示すしるしになる。ジェネラリストを名乗りながら深い専門分野をいくつか持っていない人を、私たちは疑ってかかるようになった。

<!-- We mentioned before that a common name for this skills profile is that of the “T-shaped” person, implying a blend of specialist and generalist skills. While the T-shape moniker did catch on, it comes with a major problem in the metaphor, we don't find such folks have only a single deeper skill. They usually have a few, of varying depth. We're not the only people to identify this problem, and there have been several other names proposed to describe this skill-set, although the alternatives all have their own problems. 1 -->

先に述べたように、このスキル構成には「T型」人材という呼び名がよく使われ、スペシャリストとジェネラリストのスキルを兼ね備えていることを含意している。T型という呼び名は確かに広まったが、その比喩には大きな問題がある。私たちの見る限り、そうした人が深いスキルを1つしか持っていないことはない。たいていは深さの異なるものをいくつか持っている。この問題を指摘したのは私たちだけではなく、このスキル構成を表す名前はほかにもいくつか提案されてきた。ただし、どの代案にもそれぞれ問題がある。[^1]

<figure style="text-align: center;">
<img src="https://martinfowler.com/articles/expert-generalist/t-shape.png" alt="" style="margin: 0 auto;">
</figure>

<!-- The vertical stroke of a skill set represents broader, long-lasting domains, not specific tools or frameworks. An expert generalist therefore pursues depth in distributed-data systems—partitioning and replication strategies, fault-tolerance mechanisms, consistency models, and consensus algorithms—instead of mastering only Databricks notebooks. In the cloud, they focus on cloud-native architecture: auto-scaling heuristics, multi-region fail-over etc rather than focusing on AWS-specific configuration syntax. On the front end, they study browser-based UI architecture—rendering pipelines, state-reconciliation patterns, and accessibility primitives—instead of the latest React APIs. -->

スキル構成のTの縦棒が表すのは、特定のツールやフレームワークではなく、より広く長く通用する領域である。したがってエキスパート・ジェネラリストは、Databricksのノートブックだけを極めるのではなく、分散データシステムの深さを追求する。パーティショニングとレプリケーションの戦略、耐障害性の仕組み、一貫性モデル、合意アルゴリズムといったものである。クラウドでは、AWS固有の設定の構文に注力するのではなく、オートスケーリングの経験則やマルチリージョンのフェイルオーバーといった、クラウドネイティブなアーキテクチャに焦点を当てる。フロントエンドでは、最新のReactのAPIではなく、描画パイプライン、状態の突き合わせのパターン、アクセシビリティの基本要素といった、ブラウザベースのUIアーキテクチャを学ぶ。

<!-- ### Sympathy for Related Domains -->

### 関連領域への共感

<!-- Expert generalists often find themselves in unfamiliar territory—be it a new software stack, a new domain, or a new role. Rather than chasing exhaustive detail from day one, they cultivate a rough, perceptive sense of what works in the new environment. That helps them make choices that go with the grain—even when it differs from their previous experience. -->

エキスパート・ジェネラリストは、新しいソフトウェアスタックであれ、新しい領域であれ、新しい役割であれ、見慣れない場所に身を置くことが多い。彼らは初日から細部を網羅しようとするのではなく、新しい環境で何がうまくいくかについての、大まかだが鋭い感覚を養う。その感覚があるから、以前の経験と違っていても、その環境の性質に逆らわない選択ができる。

<!--
> You don’t have to be an engineer to be a racing driver, but you do have to have mechanical sympathy
>
> -- Jackie Stewart
-->

> レーシングドライバーになるのにエンジニアである必要はない。だが、メカニカル・シンパシーは持っていなければならない。
>
> -- Jackie Stewart

<!-- Jackie Stewart, a triple Formula 1 world champion (1969-73), described how, while he wasn't an engineer of the cars he drove, he [still needed a sense of how they worked](https://www.carandclassic.com/magazine/mechanical-sympathy-understanding-our-classics/), how they responded to what the driver was trying to do, a sense he called “mechanical sympathy”. Martin Thompson [brought this concept into software](https://mechanical-sympathy.blogspot.com/2011/07/why-mechanical-sympathy.html), by talking about how a similar knowledge of how computer hardware works is vital to writing high-performance software. -->

F1で3度世界チャンピオンになったジャッキー・スチュワート（Jackie Stewart、1969〜73年）は、自分が運転する車のエンジニアではなかったものの、[車がどう動くのか](https://www.carandclassic.com/magazine/mechanical-sympathy-understanding-our-classics/)、ドライバーがしようとすることに車がどう反応するのかについての感覚はやはり必要だったと語り、その感覚を「メカニカル・シンパシー」と呼んだ。マーティン・トンプソン（Martin Thompson）は、コンピュータのハードウェアがどう動くかについて同じような知識を持つことが、高性能なソフトウェアを書くうえで欠かせないと論じて、[この概念をソフトウェアに持ち込んだ](https://mechanical-sympathy.blogspot.com/2011/07/why-mechanical-sympathy.html)。

<!-- We think that the notion of mechanical sympathy has a broader sense in software, in that we do need to cultivate such a sympathy for any adjacent domain to the ones we are working on. When working on a database design, we need such a sympathy for the user-interface so we can construct a design that will work smoothly with the user-experience. A user-experience designer needs such a sympathy with software constraints so when choosing between similarly valuable user flows, they take into account how hard it is to build them. -->

メカニカル・シンパシーという考え方は、ソフトウェアにおいてもっと広い意味を持つと私たちは考える。つまり、自分が取り組む領域に隣接するあらゆる領域に対して、こうした共感（sympathy）を養う必要がある<sup id="tnref2"><a href="#tn2">訳注2</a></sup>。データベースを設計するときには、ユーザーインターフェースへの共感が要る。そうすれば、ユーザー体験と滑らかにかみ合う設計を組み立てられる。ユーザー体験のデザイナーにはソフトウェアの制約への共感が要る。そうすれば、同じくらい価値のあるユーザーフローのどちらかを選ぶときに、それぞれを作るのがどれだけ難しいかを考えに入れられる。

<!-- Abstractions are useful, but Expert Generalists gain much by an intuitive feel for the characteristics of the platforms they use -->

<figure style="text-align: center; color: #555; font-style: italic;">
<img src="https://martinfowler.com/articles/expert-generalist/Platform%20Sympathy.png" alt="" style="margin: 0 auto;" width="360">
<figcaption>抽象化は役に立つが、エキスパート・ジェネラリストは、使うプラットフォームの特性を直観的に感じ取ることで多くを得る</figcaption>
</figure>

<!-- This also shows itself with new teams. When joining a new team, expert generalists tend to listen to the established ways that a team works, introducing different approaches thoughtfully. Even when coming in as leaders, they don't default to tearing up existing workflows in favor of those more familiar to them. Their curiosity extends to understanding why different people work in different ways, trying out unfamiliar working styles, then incorporating their experience to develop practices to improve from the current state. -->

これは新しいチームでも表れる。新しいチームに加わったとき、エキスパート・ジェネラリストはチームに定着した働き方に耳を傾け、異なるやり方は熟慮したうえで持ち込む傾向がある。リーダーとして加わる場合でも、既存の進め方を壊して自分が慣れ親しんだやり方に置き換えることを当然とはしない。彼らの好奇心は、人によって働き方が違うのはなぜかを理解することにまで及ぶ。彼らは見慣れない働き方を試し、そのうえで自分の経験を取り入れて、現状からよくしていくための実践を作り上げる。

<!-- ## Assessing Expert Generalists -->

## エキスパート・ジェネラリストの評価

<!-- We have two crucial checkpoints for spotting —and then nurturing —expert generalists: the hiring interview and ongoing career progression. -->

エキスパート・ジェネラリストを見つけ、さらに育てるうえで、決定的に重要な節目が2つある。採用面接と、その後のキャリアの進展である。

<!-- ### Hiring -->

### 採用

<!-- Traditional interview loops still revolve around product trivia—“Explain Spark’s shuffle stages,” “How does Databricks Delta time-travel work?” A candidate who has never touched those tools can still be exactly the kind of person we need: someone who quickly grasps unfamiliar concepts, breaks complex systems into manageable parts, and collaborates across functions. Focusing on a single stack or cloud provider risks filtering out such talent. -->

従来の一連の面接は、いまだに製品に関する細かな知識を中心に回っている。「Sparkのシャッフルのステージを説明してください」「Databricks Deltaのタイムトラベルはどう動きますか」といった具合である。こうしたツールに触れたことのない候補者でも、私たちが必要とするまさにその種の人でありうる。見慣れない概念をすばやくつかみ、複雑なシステムを扱える部分に分解し、職能を越えて協働できる人である。単一のスタックやクラウドプロバイダーに焦点を当てると、そうした人材をふるい落としてしまうおそれがある。

<!-- How can we tell if a generalist is an **expert** generalist? -->

<figure style="text-align: center; color: #555; font-style: italic;">
<img src="https://martinfowler.com/articles/expert-generalist/gen-or-egen.png" alt="" style="margin: 0 auto;" width="360">
<figcaption>あるジェネラリストが<strong>エキスパート</strong>・ジェネラリストかどうかは、どうすれば分かるのか。</figcaption>
</figure>

<!-- To surface that potential, widen the conversation beyond tool recall. Ask candidates to talk through past experiences: -->

その潜在能力を浮かび上がらせるには、ツールについてどれだけ覚えているかを問うだけで終わらせず、話題を広げるとよい。候補者に過去の経験を語ってもらうのである。

<!--
- How did they approach a particularly challenging situation?
- When have they ventured into an unfamiliar domain, and how did they get up to speed?
- How do they collaborate with people inside and outside their own organisation or discipline?
-->

- 特に難しい状況に、どう取り組んだか。
- 見慣れない領域に踏み込んだのはどんなときで、どうやって勝手をつかんでいったか。
- 自分の組織や専門分野の内外の人と、どう協働しているか。

<!-- These stories reveal learning velocity, systems thinking, and people skills—the raw material of an expert generalist. -->

こうした話からは、学習の速さ、システム思考、対人スキル、つまりエキスパート・ジェネラリストの原材料が見えてくる。

<!-- **Example · Process-control engineer** We once met an engineer whose entire résumé was industrial PLC work—no general-purpose language, no web, no cloud. Yet his record of diagnosing control-system failures and the questions he asked during the interview showed exceptional learning agility. Hired for those qualities, he grew into a respected technical leader and later a product owner. Rejecting him for not knowing “our” tools would have been a costly miss. -->

**例：プロセス制御のエンジニア** 以前に会ったあるエンジニアは、経歴がすべて産業用PLC<sup id="tnref3"><a href="#tn3">訳注3</a></sup>の仕事だった。汎用言語も、Webも、クラウドも経験がなかった。それでも、制御システムの故障を診断してきた実績と、面接中にした質問から、並外れた学習の機敏さがうかがえた。その資質を買って採用したところ、彼は尊敬される技術リーダーに育ち、のちにはプロダクトオーナーになった。「私たちの」ツールを知らないという理由で不採用にしていたら、高くつく取りこぼしになっていただろう。

<!-- ### Career progression -->

### キャリアの進展

<!-- Inside the organisation, narrow verticals can freeze growth: UI developers, QAs, data engineers, or cloud experts seldom step outside their lanes. The growth paths map one-to-one with vertical silos: UI Engineer → Senior UI Engineer → UI Architect, or Data Engineer → Senior Data Engineer → Principal Databricks Guru. The unintended message is, “wander outside your lane and your progress stalls. -->

組織の内部では、狭い縦割りが成長を凍りつかせることがある。UI開発者、QA、データエンジニア、クラウドの専門家が自分の持ち場の外に出ることはめったにない。成長の道筋は縦割りのサイロと一対一に対応している。UIエンジニアからシニアUIエンジニアを経てUIアーキテクトへ、あるいはデータエンジニアからシニアデータエンジニアを経てプリンシパルDatabricks達人へ、という具合である。意図せず伝わるメッセージは「持ち場の外をうろつけば、昇進は止まる」というものである。

<!-- We have found that encouraging people to experiment—letting them make mistakes and learn in adjacent disciplines—yields remarkable benefits. A business analyst writing code out of curiosity, a front-end engineer dabbling in DevOps, a data engineer trying product analysis: each cross-pollination broadens both the individual and the team. -->

人々に実験を促すと、つまり隣接する分野で失敗し学ぶのを許すと、目覚ましい成果が得られることが分かってきた。好奇心からコードを書くビジネスアナリスト、DevOpsをかじるフロントエンドエンジニア、プロダクト分析を試すデータエンジニア。分野をまたぐこうした交流の一つひとつが、個人とチームの両方の幅を広げる。

<!-- **Example · Medical-domain analyst** A non-technical professional from healthcare joined us as a business analyst. His passion for tech pulled him into code reviews and pairing sessions. Over time he became an outstanding tech lead and a broader strategic thinker than many traditional “pure” engineers. -->

**例：医療分野のアナリスト** 医療分野出身で技術職ではなかった人が、ビジネスアナリストとして私たちに加わった。技術への情熱から、彼はコードレビューやペアリングのセッションに引き込まれていった。やがて彼は傑出したテックリードになり、従来の多くの「純粋な」エンジニアよりも視野の広い戦略的な思考の持ち主になった。

<!-- Both stories underscore the same lesson: if we base assessment and advancement solely on a checklist of tools, we forfeit the chance to work with brilliant, adaptable people—and we hamper the organisation's ability to innovate. -->

2つの話が強調する教訓は同じである。評価や昇進をツールのチェックリストだけに基づかせると、優秀で適応力のある人と働く機会を失い、組織が革新する力も損なう。

<!-- ## Growing Expert Generalists -->

## エキスパート・ジェネラリストの育成

<!-- ### From Tools to Fundamentals -->

### ツールから基礎へ

<!-- IT trends get triggered by pivotal inventions that enable new business opportunities. Product providers and tool vendors quickly build products, and the industry focus often shifts to expertise in tools and frameworks rather than the underlying technical trends. For example, in the 1990s, when graphical-user-interface two-tier architectures were popular, the essential skill was mastering Object-Oriented Programming — its iterative, collaborative design — yet most attention centred on tools like Rational Rose, the C++ programming language, and frameworks such as Microsoft Foundation Classes. When the Web arrived, understanding Web architecture and global-scale caching was crucial, but early hype gravitated toward technologies like J2EE. In today's cloud era, with complex microservice based architectures, big-data technologies, and expansive DevOps toolchains, the foundational discipline of distributed systems is often overlooked while certifications in specific tools dominate. -->

ITの潮流は、新たなビジネスの機会を開く画期的な発明をきっかけに起こる。製品の提供者やツールベンダーはすばやく製品を作り、業界の関心は、その下にある技術の潮流よりもツールやフレームワークの専門知識に移りがちである。たとえば1990年代、グラフィカルユーザーインターフェースを持つ2層アーキテクチャが流行したとき、本質的なスキルはオブジェクト指向プログラミングと、その反復的で協働的な設計を身につけることだった。ところが注目のほとんどは、Rational Roseのようなツール、C++というプログラミング言語、Microsoft Foundation Classesのようなフレームワークに集まった。Webが登場したときには、Webのアーキテクチャと地球規模のキャッシュを理解することが決定的に重要だったが、初期の熱狂はJ2EEのような技術に引き寄せられた。複雑なマイクロサービスベースのアーキテクチャ、ビッグデータ技術、膨大なDevOpsのツールチェーンを抱える今日のクラウドの時代には、分散システムという基礎となる分野がしばしば見過ごされ、特定のツールの認定資格が幅をきかせている。

<!-- One of the biggest problems with excessive focus on tools and framework expertise is when it is cemented into organizational structures. Teams and organisations get structured around tool expertise, with hardened boundaries making it difficult for people from one team to acquire skills from others. Beyond language preferences like Python or Java, you can see this crystallise in the three most common software verticals—Application Development, Data Engineering, and DevOps. Are labels like “Application Development,” “DevOps,” and “Data Engineer” just harmless shorthand for the work we do? Not really. Once these words harden into career lanes, they solidify the very silos that the **Agile and DevOps culture** was meant to dismantle. The labels become an organisational anti-pattern—turning flow into a series of hand-offs when it should be a cross-functional sprint. All three share the same distributed-systems foundations, and anyone who masters those fundamentals can navigate all three without getting lost in each vertical's ever-growing toolset. An expert generalist recognizes this and makes the deliberate effort to master those fundamentals. -->

ツールやフレームワークの専門知識に偏りすぎることの最大の問題の1つは、それが組織構造に固定されてしまうことである。チームや組織がツールの専門知識を軸に編成され、境界が硬くなって、あるチームの人が別のチームからスキルを得るのが難しくなる。PythonかJavaかといった言語の好みにとどまらず、これは最もよくある3つのソフトウェアの縦割り、すなわちアプリケーション開発、データエンジニアリング、DevOpsとして結晶化しているのが見て取れる。「アプリケーション開発」「DevOps」「データエンジニア」といったラベルは、私たちの仕事を表す無害な略称にすぎないのだろうか。そうではない。これらの言葉がキャリアの持ち場として固まると、**アジャイルとDevOpsの文化**が解体しようとしていたサイロそのものを固めてしまう。ラベルは組織のアンチパターンになり、職能横断のスプリントであるべき流れを、引き継ぎの連続に変えてしまう。3つとも同じ分散システムの基礎を共有しており、その基礎を身につけた人なら誰でも、それぞれの縦割りで増え続けるツール群に迷い込むことなく、3つすべてを渡り歩ける。エキスパート・ジェネラリストはこのことを認識しており、意識してその基礎を身につけようと努める。

<!-- Understanding of light and composition is valuable whatever tools we use for the portrait -->

<figure style="text-align: center; color: #555; font-style: italic;">
<img src="https://martinfowler.com/articles/expert-generalist/FundamentalsRatherThanTools.png" alt="" style="margin: 0 auto;" width="300">
<figcaption>肖像画にどんな道具を使うとしても、光と構図の理解には価値がある</figcaption>
</figure>

<!-- Why does our attention keep drifting toward tool expertise? It isn't because people are shortsighted or lazy; it's because the fundamentals are hard to see amid the noise. Key ideas hide under stacks of product docs, YouTube tutorials, vendor blogs, and conference talks. At one end of the spectrum lie dense academic papers and university courses; at the other, vendor certifications tied to a single product. Connecting these dots — cutting through the surface to reach the essentials — takes deliberate effort. One proven aid is the language of patterns: reusable problem-solution pairs that capture the core principle without the brand labels. That's why we belive in investing in exploring, distilling, and sharing such patterns — so the industry conversation can shift from “Which tool should I learn next?” to “Which underlying principles and patterns must I master?” -->

なぜ私たちの注意はツールの専門知識へと流れ続けるのか。人々が近視眼的だったり怠惰だったりするからではない。雑音の中では基礎が見えにくいからである。鍵となる考えは、山のような製品ドキュメント、YouTubeのチュートリアル、ベンダーのブログ、カンファレンスの講演の下に隠れている。一方の端には難解な学術論文や大学の講義があり、もう一方の端には単一の製品に結びついたベンダーの認定資格がある。これらの点を結びつけること、つまり表面を切り開いて本質に至ることには、意識的な努力が要る。実績のある助けの1つは、パターンという言語である。パターンとは、ブランド名を抜きにして中核の原理をとらえた、再利用できる問題と解決の組である。だからこそ私たちは、そうしたパターンを探り、蒸留し、共有することに投資する価値があると信じている。そうすれば業界の会話を「次はどのツールを学ぶべきか」から「根底にあるどの原理とパターンを身につけなければならないか」へと移せる。

<!-- In our experience, the good grasp of this common language of patterns and principles also strengthens the [product-service partnership](https://martinfowler.com/articles/product-service-partnerships.html). Today the relationship is often one-way: product teams ship features, service teams consume APIs. Product teams decide how to certify an engineer as an expert in a product and service teams aim to do those certifications. Cloud providers and tool vendors often demand a certain number of “certified professionals” before they will recognise a service provider as a competent partner. Yet our experience shows little correlation between [certifications and competence](https://martinfowler.com/bliki/CertificationCompetenceCorrelation.html). The focus on fundamentals pays off when competence is most needed: an engineer versed in Raft can untangle a Kubernetes control-plane stall that might puzzle several certified admins, and a Delta Lake write anomaly can be resolved from first-principles reasoning about optimistic-concurrency control instead of searching vendor docs. Once developers across roles share the lingua franca of a system's internals, the partnership becomes bidirectional — both sides can diagnose, propose, and refine solutions together. Better yet, the engineers who have a good grasp of the fundamentals are able to partner well with multiple product and platform teams, without needing to have product specific training for each product -->

私たちの経験では、パターンと原理というこの共通言語をよくつかんでいると、[製品ベンダーとサービス企業の協力関係](https://martinfowler.com/articles/product-service-partnerships.html)も強まる。今日、その関係は一方通行であることが多い。製品側のチームは機能を出荷し、サービス側のチームはそのAPIを使う。製品側のチームは、エンジニアをその製品の専門家として認定する方法を決め、サービス側のチームはその認定を取ることを目指す。クラウドプロバイダーやツールベンダーは、サービス提供者を有能なパートナーと認める前に、一定数の「認定技術者」を求めることが多い。しかし私たちの経験では、[認定資格と能力](https://martinfowler.com/bliki/CertificationCompetenceCorrelation.html)のあいだにはほとんど相関がない。基礎に重きを置くことは、能力が最も必要とされるときに報われる。Raftに通じたエンジニアは、認定を受けた管理者が何人も首をひねりかねないKubernetesのコントロールプレーンの停止を解きほぐせる。Delta Lakeの書き込みの異常も、ベンダーのドキュメントを探し回るのではなく、楽観的並行性制御についての第一原理からの推論で解決できる。役割を越えて開発者たちがシステムの内部についての共通語を共有すれば、協力関係は双方向になり、双方が一緒に問題を診断し、解決策を提案し、磨き上げられる。さらによいことに、基礎をよくつかんでいるエンジニアは、製品ごとに製品固有の研修を受けなくても、複数の製品チームやプラットフォームチームとうまく協力できる。

<!-- ### An Example Workshop: Breaking silos and building partnerships -->

### ワークショップの例：サイロを壊し、協力関係を築く

<!-- We've seen that we can grow the Expert Generalist skill through mentoring and exposure to varied ecosystems, but one of the consequences of recognizing Expert Generalist as a first-class skill is that we should provide training in a similar way that we do with specialist skills. Such training currently barely exists in our profession. We've begun to fill that gap with workshops that are deliberately focused on developing the Expert Generalist competence, and we think there should be more training along these lines. -->

エキスパート・ジェネラリストのスキルは、メンタリングや多様なエコシステムに触れることで伸ばせることを私たちは見てきた。しかし、エキスパート・ジェネラリストを第一級のスキルと認めるなら、スペシャリストのスキルと同じように研修も用意すべきである。そうした研修は、現在この職業にはほとんど存在しない。そこで、エキスパート・ジェネラリストとしての能力を育てることに意図して焦点を当てたワークショップで、その空白を埋め始めた。この方向の研修はもっと増えるべきだと考えている。

<!-- To help stimulate thinking about this, here's the details of such a workshop, aimed at developers to connect Application Development, Data Engineering, and DevOps. The workshop views this work through a distributed systems lens, shifting attention to shared building blocks and establishing a common language across teams. Although this example is developer-centric, we think the same principle can be adapted just as effectively to any role that benefits from cross-disciplinary insight. -->

これについて考えるきっかけになるよう、そうしたワークショップの詳細を紹介する。開発者を対象に、アプリケーション開発、データエンジニアリング、DevOpsをつなぐことを狙ったものである。このワークショップはこれらの仕事を分散システムというレンズを通して見ることで、共通の構成要素へと注意を移し、チームをまたぐ共通言語を確立する。この例は開発者中心だが、同じ原則は、分野を越えた洞察から益を得るどんな役割にも、同じくらい効果的に応用できると私たちは考えている。

<figure style="text-align: center;">
<img src="https://martinfowler.com/articles/expert-generalist/dist-workshop.png" alt="" style="margin: 0 auto;" width="400">
</figure>

<!-- As we saw earlier, each discipline—Application Development, Data Engineering, and DevOps—faces the same distributed-systems realities, yet we still lack a shared language. The key challenges of these systems are the same. They must replicate state, tolerate partial failures, and still offer consistency guarantees to end users. A catalogue of patterns around the implementation of partitioning, replication, consistency, and consensus—that lets every team talk about the fundamentals without tool-specific jargon is a good start. One workshop will not turn people into expert generalists, but it does give them a head-start and a clear window into the challenges their peers tackle every day. That visibility lowers the barrier to cross-discipline tasks and deepens everyone's understanding of the products and platforms they use. -->

先に見たように、アプリケーション開発、データエンジニアリング、DevOpsのどの分野も、同じ分散システムの現実に直面している。それなのに私たちには、いまだに共通の言語がない。これらのシステムの主要な課題は同じである。状態を複製し、部分的な障害に耐え、それでもエンドユーザーに一貫性の保証を提供しなければならない。パーティショニング、レプリケーション、一貫性、合意の実装にまつわるパターンのカタログがあれば、どのチームもツール固有の用語なしに基礎について話せるようになる。これはよい出発点である。1回のワークショップで人がエキスパート・ジェネラリストになるわけではない。しかしワークショップに参加すれば、よいスタートを切れるうえ、同僚たちが日々どんな課題に取り組んでいるかもよく分かる。それが分かると、分野をまたぐ作業への障壁が下がり、誰もが自分の使う製品やプラットフォームへの理解を深められる。

<!-- ### The workshop structure - Building the miniature -->

### ワークショップの構成：ミニチュアを作る

<!-- One of the challenges in teaching the abstract patterns is that the developers need to do some mental mapping to connect the pattern to the product in use. This is why we chose an approach to structure the workshops around specific products, but then focus on the patterns that are most relevant and using the product as a window into the broader concepts. -->

抽象的なパターンを教えるうえでの課題の1つは、開発者がパターンと使っている製品とを結びつけるために、頭の中で対応づけをしなければならないことである。だから私たちは、ワークショップを特定の製品を軸に構成しつつ、最も関係の深いパターンに焦点を当て、製品をより広い概念をのぞく窓として使うやり方を選んだ。

<!-- The way we structured the workshops to teach distributed-system patterns, is by coding pocket versions of Kafka, Kubernetes, and Delta Lake. The idea is to pick a flagship product from each broad area of specialty, and build it step by step. Implementing a flagship system in just a few hundred lines flips your perspective from 'a user' of a product to 'a builder'. An important mindset shift. To keep the exercise grounded in reality, write it in the product's own language, mirror its file and method names, and rely on real infrastructure — ZooKeeper or etcd, an on-disk log, live sockets. The result stays close enough to the original to highlight the pivotal design choices while still giving you a safe canvas for experimentation. This approach is powerful, because each target is often open source, the moment the miniature works, you can open the full codebase on GitHub, recognise the directory structure, and feel confident submitting a patch. The miniature is not a toy; it is a gateway. -->

分散システムのパターンを教えるワークショップでは、Kafka、Kubernetes、Delta Lakeの小型版をコーディングする。考え方は、幅広い専門分野それぞれから代表的な製品を1つ選び、それを一歩ずつ作ることにある。代表的なシステムをわずか数百行で実装すると、製品の「利用者」から「作り手」へと視点がひっくり返る。これは重要な考え方の転換である。演習を現実に根ざしたものにするため、製品自身の言語で書き、そのファイル名やメソッド名をなぞり、ZooKeeperやetcd、ディスク上のログ、実際のソケットといった本物の基盤に頼る。できあがったものは、要となる設計上の選択を浮き彫りにできる程度に本物に近いまま、安全に実験できる場にもなる。このやり方が強力なのは、対象の多くがオープンソースだからである。ミニチュアが動いた瞬間に、GitHubで本物のコードベース全体を開き、ディレクトリ構成に見覚えを感じ、自信をもってパッチを送れる。ミニチュアはおもちゃではなく、入口なのである。

<!-- We have three workshops, one for each of the three systems. -->

ワークショップは3つあり、3つのシステムそれぞれに1つずつ対応する。

<!-- #### Build Your Own Kafka — a miniature written in Java. -->

#### 自分で作るKafka：Javaで書くミニチュア

<!-- We use ZooKeeper for membership and store every message in a single append-only log. Even on one node you meet the classic fsync dilemma: flush every write for safety or batch for speed. Add a second process and you're suddenly faced with many decisions. You need partition leader election, quorum acknowledgements, an in-sync replica list, and a high-water-mark so consumers never read uncommitted data. (A cluster-wide controller comes later, once multiple partitions appear.) Each mechanism maps to a production feature in Kafka. After walking this code you recognise why a broker stalls when a replica slows and know exactly which metric to graph next time it happens. The takeaway pattern is simple: an append-only log guarded by quorum replication—a design you will encounter throughout modern distributed systems. -->

メンバーシップの管理にはZooKeeperを使い、すべてのメッセージを1つの追記専用ログに保存する。ノードが1つでも、古典的なfsyncのジレンマに出会う。安全のために書き込みごとにフラッシュするか、速さのために何回分かまとめてフラッシュするかである。2つ目のプロセスを加えると、とたんに多くの判断を迫られる。パーティションのリーダー選出、クォーラムによる確認応答、同期レプリカのリスト、そしてコミットされていないデータをコンシューマーが決して読まないようにするためのハイウォーターマークが必要になる。（クラスター全体のコントローラーは、複数のパーティションが現れたあとで登場する。）それぞれの仕組みは、Kafkaの本番の機能に対応している。このコードをたどると、レプリカが遅くなるとなぜブローカーが止まるのかが分かり、次にそれが起きたときにどの指標をグラフにすればよいかが正確に分かる。持ち帰るパターンは単純である。クォーラムによる複製で守られた追記専用ログであり、現代の分散システムのいたるところで出会う設計である。

<!-- #### Kubernetes from the Inside Out. -->

#### 内側から見るKubernetes

<!-- Start by writing a controller that watches a JSON document in etcd, then calls reconcile() until the local Docker daemon reflects that desired state. Very quickly you have to choose how to list running containers, queue events, and keep spec and status distinct—exactly the concerns that dominate the Kubernetes code base. Add real failure cases and things get tricky. What should the controller do when a container exits? How does a Postgres container keep its data? Each decision forces you to reason about restart policies and persistent-volume claims. After that exercise, the dense Go structs in kube-controller-manager feel like natural continuations of a model you already understand. The core learning: the power of a declarative desired state converged by reconcile loops - the common pattern of orchestration in modern distributed systems -->

まず、etcd上のJSONドキュメントを監視し、ローカルのDockerデーモンがその望ましい状態を反映するまでreconcile()を呼び続けるコントローラーを書く。すぐに、実行中のコンテナをどう一覧するか、イベントをどうキューに積むか、specとstatusをどう区別しておくかを選ばなければならなくなる。これらはまさにKubernetesのコードベースで中心となる関心事である。現実の障害のケースを加えると、話はややこしくなる。コンテナが終了したら、コントローラーは何をすべきか。Postgresのコンテナはどうやってデータを保つのか。どの判断も、再起動ポリシーや永続ボリュームの要求（persistent-volume claim）について考えることを迫る。この演習のあとでは、kube-controller-managerの込み入ったGoの構造体が、すでに理解しているモデルの自然な続きに感じられる。中核となる学びは、望ましい状態を宣言し、reconcileループによって実際の状態をそこへ収束させる仕組みの力である。これは現代の分散システムにおけるオーケストレーションの共通パターンである。

<!-- #### ACID on Object Storage - A miniature Delta Lake. -->

#### オブジェクトストレージ上のACID：ミニチュアのDelta Lake

<!-- Create a directory of Parquet files and pair it with a text log; each data change appends a JSON file naming the new data file. Move this setup into a miniature object store and every append becomes its own key-value write, with the Parquet file as the value. To handle concurrent writers, wrap the append in an optimistic lock that retries if the log tail changes. After a dozen commits start-up drags, so you add a checkpoint file and learn first-hand why Delta Lake emits one every N transactions. From there, time-travel queries drop out naturally from the log-plus-checkpoint design. The key takeaway, achieving ACID guarantees on eventually consistent storage through an immutable transaction log, optimistic concurrency, and periodic checkpointing - a pattern vital for modern data lakehouses. -->

Parquetファイルを置くディレクトリを作り、それをテキストのログと組み合わせる。データを変更するたびに、新しいデータファイルの名前を記したJSONファイルをログに追記する。この構成をミニチュアのオブジェクトストアに移すと、追記の一つひとつが、Parquetファイルを値とする独立したキーバリューの書き込みになる。複数の書き手が同時に書き込むのに対処するため、追記を楽観的ロックで包み、ログの末尾が変わっていたら再試行する。コミットが十数件たまると起動が遅くなるので、チェックポイントファイルを加え、Delta LakeがN件のトランザクションごとにチェックポイントを出力する理由を身をもって学ぶ。そこからは、ログとチェックポイントを組み合わせた設計から、タイムトラベルクエリが自然に導かれる。要点は、不変のトランザクションログ、楽観的並行性、定期的なチェックポイントによって、結果整合性しかないストレージの上でACIDの保証を実現することである。これは現代のデータレイクハウスに欠かせないパターンである。

<!-- Each miniature leaves you with a concrete pattern — append-only log, reconcile loop, optimistic commit—that travels well beyond the original context. When the next new tool arrives, you'll recognise the pattern first and the product name second, which is precisely the habit that turns professionals into Expert Generalists. -->

どのミニチュアも、追記専用ログ、reconcileループ、楽観的コミットといった具体的なパターンを残してくれる。そのパターンは元の文脈を大きく越えて通用する。次に新しいツールが現れたとき、あなたはまずパターンを見て取り、製品名はその次になる。それこそが、職業人をエキスパート・ジェネラリストに変える習慣である。

<!-- ## Expert Generalists still need Specialists -->

## エキスパート・ジェネラリストにもスペシャリストは必要

<!-- While we've spent this article praising the Expert Generalist, we simultaneously do not deny the value of specialist knowledge. Even the most skilled Expert Generalist may have to spend valuable time figuring out the details of how to do something with a new platform. Their knowledge of common patterns helps them know what to look for, their skill helps them research faster, but it's still longer than what a specialist already knows. Furthermore an Expert Generalist may miss a vital technique that's particular to a domain, essentially because the Expert Generalist doesn't know what they don't know - a trap a specialist is far less likely to fall into. In our experience, a team of Expert Generalists without specialist knowledge of the core technology of their work will still get the job done, but will be significantly slower than a team with specialist skills on board. -->

この記事ではエキスパート・ジェネラリストを称えてきたが、同時に私たちはスペシャリストの知識の価値を否定しない。最も腕のよいエキスパート・ジェネラリストでも、新しいプラットフォームで何かをする細かなやり方を突き止めるのに、貴重な時間を費やさなければならないことがある。共通のパターンの知識は何を探せばよいかを教えてくれるし、そのスキルがあれば調べるのも速いが、それでもスペシャリストがすでに知っていることに比べれば時間がかかる。さらに、エキスパート・ジェネラリストは、ある領域に特有の欠かせない技法を見落とすことがある。要するに、エキスパート・ジェネラリストは自分が何を知らないかを知らないからであり、これはスペシャリストならはるかに陥りにくい罠である。私たちの経験では、仕事の中核となる技術についてスペシャリストの知識を持たないエキスパート・ジェネラリストのチームでも、仕事はやり遂げる。ただし、スペシャリストのスキルを持つ人がいるチームよりかなり遅くなる。

<figure style="text-align: center;">
<img src="https://martinfowler.com/articles/expert-generalist/still-need-specialists.png" alt="" style="margin: 0 auto;" width="300">
</figure>

<!-- The point here is that to be the most efficient, the team needs some specialist skill. There needs to be at least one deep specialist on a team for any core technology that the team is working with. But we've found that, providing the team is collaborating effectively, we don't need very many. Often one or maybe two people is quite enough. -->

ここでの要点は、最も効率よく進めるには、チームにいくらかのスペシャリストのスキルが必要だということである。チームが扱う中核の技術ごとに、少なくとも1人の深いスペシャリストがチームにいる必要がある。しかし私たちの見てきたところ、チームが効果的に協働している限り、多くは要らない。たいていは1人、場合によっては2人いれば十分である。

<!-- With someone with specialist knowledge present, a less knowledgeable Expert Generalist can quickly ask a question when they are faced with a task that needs the depth. Similarly the specialist should review the work of less knowledgeable colleagues, so they can spot when folks are taking the wrong path and show them the better way. -->

スペシャリストの知識を持つ人がいれば、スペシャリストほどその分野に詳しくないエキスパート・ジェネラリストは、深さが必要な作業に直面したときすぐに質問できる。同じように、スペシャリストは、自分ほどその分野に詳しくない同僚の仕事をレビューすべきである。そうすれば、誰かが誤った道に進んでいるのに気づき、よりよいやり方を示せる。

<!-- We think it is important to have such a specialist available full-time on the team. Much of their value comes from being responsive to questions and issues as they come up. In this situation, the important cost to monitor is the [Cost of Delay](https://en.wikipedia.org/wiki/Cost_of_delay) - the speed of resolving questions is much more important that the utilization of the specialists. So it's worth having a full-time specialist even if it means they aren't fully occupied.2 -->

そうしたスペシャリストがチームにフルタイムでいることが重要だと、私たちは考えている。その価値の多くは、質問や問題が出てきたそのときに応じられることから生まれる。この状況で注視すべき重要なコストは[遅延コスト（Cost of Delay）](https://en.wikipedia.org/wiki/Cost_of_delay)である。質問を解決する速さのほうが、スペシャリストの稼働率よりはるかに重要である。だから、手が空く時間があるとしても、フルタイムのスペシャリストを置く価値はある。[^2]

<!-- All of this does need everyone involved to have right kind of collaborative attitudes. The specialist needs to be someone who is keen to share their knowledge with everyone else on the team, and is approachable with dumb questions. The Expert Generalists need be comfortable demonstrating their ignorance, and actually enjoy being told they are doing something wrong in an unfamiliar environment. All in all there needs to be plenty of psychological safety around. -->

こうしたことすべてには、関わる全員がふさわしい協働の姿勢を持っていることが必要である。スペシャリストは、自分の知識をチームの全員と進んで分かち合い、ばかげた質問でも気軽にできる相手でなければならない。エキスパート・ジェネラリストは、自分の無知をさらけ出すことに抵抗がなく、見慣れない環境で間違ったことをしていると指摘されるのを実際に楽しめなければならない。要するに、心理的安全性が十分にある必要がある。

<!-- The wider experience of Expert Generalists enables them to provide new perspectives to specialists, helping them grow outside of their silo. -->

<figure style="text-align: center; color: #555; font-style: italic;">
<img src="https://martinfowler.com/articles/expert-generalist/perspectives.png" alt="" style="margin: 0 auto;" width="360">
<figcaption>エキスパート・ジェネラリストは経験が広いので、スペシャリストに新しい視点をもたらし、スペシャリストがサイロの外で成長するのを助けられる。</figcaption>
</figure>

<!-- And, of course, the people with specialist skills can often be Expert Generalists themselves, with the specialty being legs in their T. -->

そしてもちろん、スペシャリストのスキルを持つ人自身がエキスパート・ジェネラリストであることも多い。その場合の専門分野は、その人の「T」の脚にあたる。

<!-- The flip-side of this is the danger of teams that consist only of specialists. Things outside their specialty can easily be missed. For example a data engineering team that's full of specialist data engineers can miss anything that isn't specific to data engineering, such as quality strategy, release management, and value articulation. -->

この裏返しが、スペシャリストだけで構成されたチームの危うさである。専門の外にあることは簡単に見落とされる。たとえば、スペシャリストのデータエンジニアばかりのデータエンジニアリングチームは、品質戦略、リリース管理、価値の言語化のように、データエンジニアリングに固有ではないことを見落としかねない。

<!-- ## Expert Generalists in the Age of LLMs -->

## LLM時代のエキスパート・ジェネラリスト

<!-- Large Language Models and tools based on LLMs are growing in prominence. We've observed that Expert Generalist capabilities are considerably more valuable with these LLMs. The relationship between Expert Generalists and LLMs is often similar to that between Expert Generalists and specialists in a team. Similarly to a specialist, an LLM can rapidly answer questions that an Expert Generalist will have when working in a new domain. This significantly lowers the barrier for exploring completely new and unfamiliar tools, offering a quick way to get started. -->

大規模言語モデル（LLM）と、LLMに基づくツールの存在感が増している。こうしたLLMがあると、エキスパート・ジェネラリストの能力がかなり価値を増すことを、私たちは観察してきた。エキスパート・ジェネラリストとLLMの関係は、チームにおけるエキスパート・ジェネラリストとスペシャリストの関係に似ていることが多い。スペシャリストと同じように、LLMは、エキスパート・ジェネラリストが新しい領域で働くときに抱く疑問にすばやく答えられる。これにより、まったく新しく見慣れないツールを探る障壁が大きく下がり、すばやく取りかかる手段が得られる。

<figure style="text-align: center;">
<img src="https://martinfowler.com/articles/expert-generalist/eg-with-llms.png" alt="" style="margin: 0 auto;" width="300">
</figure>

<!-- An Expert Generalist, armed with a solid grasp of fundamentals and the knack to master principles and patterns, can truly harness the power of LLMs. They're not just asking an LLM to write code in a new language; they're able to ask more insightful questions, critically assess the AI-generated suggestions against their broader understanding, and adapt those suggestions to fit sound architectural patterns. Their curiosity discourages them from simply accepting an answer, but to understand how proposed solutions work - which is exactly the behavior needed to overcome the unreliability inherent in LLM-given advice. -->

基礎をしっかりつかみ、原理とパターンを身につけるこつを備えたエキスパート・ジェネラリストは、LLMの力を本当に引き出せる。彼らはLLMに新しい言語でコードを書かせるだけではない。より洞察に富んだ質問をし、AIが生成した提案を自分の広い理解に照らして批判的に評価し、その提案を健全なアーキテクチャのパターンに合うよう手直しできる。彼らの好奇心は、答えをただ受け入れることを思いとどまらせ、提案された解決策がどう動くのかを理解するよう促す。これはまさに、LLMの助言に本来つきまとう信頼性の低さを乗り越えるのに必要なふるまいである。

<!-- We've noticed that Expert Generalists approach working with LLMs in a different way. Rather than looking for “the answer”, they prompt them to generate questions, explaining mechanisms, and providing examples and even tools that help explore the underlying mechanisms of an idea. -->

エキスパート・ジェネラリストがLLMとの作業に異なるやり方で取り組むことにも、私たちは気づいた。彼らは「答え」を求めるのではなく、LLMに問いを生成させ、仕組みを説明させ、考えの根底にある仕組みを探るのに役立つ例や、さらにはツールまで示させる。

<!-- So, despite the early days of this technology, we think that the rise of LLMs will further enhance the importance of skilled Expert Generalists, and thus incentivize enterprises to put more effort into identifying, and training people with these skills. -->

だから、この技術はまだ初期段階にあるものの、LLMの台頭は腕のよいエキスパート・ジェネラリストの重要性をさらに高めると私たちは考えている。ひいては、企業がこうしたスキルを持つ人を見つけて育てることにより力を注ぐ動機になるだろう。

<!-- ## Why Organizations Need Expert Generalists -->

## 組織がエキスパート・ジェネラリストを必要とする理由

<!-- The simplest reason why organizations should pay more attention to Expert Generalists is the loss of opportunities to staff teams. Finding exactly the right kind of specialist limits the candidate pool, either from hiring from outside, or by internal transfers. As long as there's enough specialist skill available to assist, Expert Generalists often do as well, indeed often better, than adding another specialist. -->

組織がエキスパート・ジェネラリストにもっと注意を払うべき最も単純な理由は、チームに人を配置する機会を逃していることである。ちょうど合う種類のスペシャリストを探すと、外部からの採用であれ社内の異動であれ、候補者の母集団が限られる。手助けできるだけのスペシャリストのスキルが十分にある限り、エキスパート・ジェネラリストは、スペシャリストをもう1人加えるのと同じくらい、実際にはそれ以上にうまくやることが多い。

<!-- But the benefits of Expert Generalists go further than that. Modern software systems involve many components, needing collaboration between specialties to deliver features to production. Too often we see stifled communication, with folks blocked while waiting on dependent teams to schedule necessary work. Lots of these queues between teams impedes flow, slowing down the release of valuable features. -->

しかし、エキスパート・ジェネラリストの利点はそれだけにとどまらない。現代のソフトウェアシステムは多くのコンポーネントからなり、機能を本番に届けるには専門分野どうしの協働が必要になる。意思疎通が滞り、依存先のチームが必要な作業を予定に入れるのを待って人々が足止めされているのを、私たちはあまりにも頻繁に目にする。チーム間にこうした待ち行列がたくさんあると流れが妨げられ、価値ある機能のリリースが遅れる。

<!-- Expert Generalists can unplug the pipes. Sometimes they do this by making the interaction smoother due to their overlapping skills, sometimes they know enough to do some of these dependent tasks themselves. Indeed one of the greatest values an Expert Generalist brings is the ability to Get Things Done. The customer-focus drives a good Expert Generalist to use their collaborativeness, curiosity, and skills blend to drive features to completion. If it requires crossing competency boundaries, they will find a way to do it. If they need to rapidly acquire some deeper skills, they will do so. They do risk taking on more than they can chew in the process, but that ability to close the deal is often imperative in getting critical software out the door. -->

エキスパート・ジェネラリストは、こうした詰まりを解消できる。重なり合うスキルを生かしてやりとりを滑らかにすることもあれば、依存する作業の一部を自分でこなせるだけの知識を持っていることもある。実際、エキスパート・ジェネラリストがもたらす最大の価値の1つは、物事をやり遂げる力である。よいエキスパート・ジェネラリストは顧客志向に突き動かされ、協働性、好奇心、スキルの組み合わせを使って、機能を完成まで推し進める。コンピテンシー（competency）の境界を越える必要があれば、その方法を見つける。より深いスキルをすばやく身につける必要があれば、そうする。その過程で手に負えないほど引き受けてしまう危険はある。しかし最後までやりきるその力は、重要なソフトウェアを世に出すうえで欠かせないことが多い。

<!-- Expert Generalists are particularly valuable at working across the specialist skill boundaries, handling interactions and filling in gaps. -->

<figure style="text-align: center; color: #555; font-style: italic;">
<img src="https://martinfowler.com/articles/expert-generalist/get-done.png" alt="" style="margin: 0 auto;">
<figcaption>エキスパート・ジェネラリストは、スペシャリストのスキルの境界をまたいで働き、やりとりをさばき、隙間を埋めることに特に力を発揮する。</figcaption>
</figure>

<!-- The ability to see complex systems across their full breadth can be essential when things go wrong. Faults are often not in the depth of a single technology, but in the implicit interactions between them. If specialists can't see the whole picture, they easily miss what falls between the gaps. -->

複雑なシステムをその幅全体にわたって見渡す力は、物事がうまくいかなくなったときに欠かせないことがある。障害は、単一の技術の深いところではなく、技術どうしの暗黙のやりとりの中にあることが多い。スペシャリストが全体像を見られなければ、隙間に落ちたものを容易に見落とす。

<!-- The presence of Expert Generalists crossing the competency boundaries can also increase knowledge transfer between competency groups, increasing everyone's sympathy for related domains. This mechanism also encourages specialists to explore the Expert Generalist skill for themselves. -->

コンピテンシーの境界を越えて動くエキスパート・ジェネラリストがいると、コンピテンシーごとのグループのあいだの知識の移転も増え、誰もが関連領域への共感を深める。この仕組みは、スペシャリストが自らエキスパート・ジェネラリストのスキルを探ることも促す。

<!-- Specialists tend to use their familiar tool in contexts where it doesn't make sense. We can't fault them for that, if you've never seen a screwdriver, you'll naturally reach for a hammer first. Expert Generalists are more likely to pick appropriate tools. There is a risk there, of introducing too many tools into an environment. Sometimes it's better to use a familiar-but-inferior tool, than to introduce a complicated tool for a narrow task that's a burden once the Expert Generalist moves on. A wise Expert Generalist will take that factor into account. -->

スペシャリストは、なじみのツールが合わない場面でも、それを使いがちである。それを責めることはできない。ドライバーを見たことがなければ、まずハンマーに手が伸びるのは当然である。エキスパート・ジェネラリストのほうが、適切なツールを選ぶ可能性が高い。ただしそこには、環境にツールを持ち込みすぎる危険がある。狭い作業のために複雑なツールを導入すると、エキスパート・ジェネラリストが去ったあとで重荷になる。それよりも、なじみはあるが劣るツールを使うほうがよい場合もある。賢明なエキスパート・ジェネラリストは、その点も考慮に入れる。

<!-- Those who are familiar with more tools, are better able to choose the right tool for the job. -->

<figure style="text-align: center; color: #555; font-style: italic;">
<img src="https://martinfowler.com/articles/expert-generalist/right-tool.png" alt="" style="margin: 0 auto;" width="360">
<figcaption>より多くのツールを知っている人ほど、仕事に合ったツールを選べる。</figcaption>
</figure>

<!-- The broad view that Expert Generalist develops naturally leads them towards leadership roles. Crossing specialties encourages them to develop communication skills, particularly skills on explaining different disciplines to each other. Collaboration naturally grows relationships with key people around an organization. Customer-focus, Getting Things Done, build credibility with business leadership. Organizations that take deliberate steps to nurture Expert Generalists can reap the reward by growing technologists with a strategic perspective, without necessarily pushing them into management tracks. -->

エキスパート・ジェネラリストが培う広い視野は、自然と彼らをリーダーの役割へと導く。専門分野を越えることで、コミュニケーションのスキル、特に、異なる分野の人どうしに互いの分野を説明するスキルが育つ。協働すれば、組織じゅうの鍵となる人々との関係が自然に育つ。顧客志向と物事をやり遂げる力は、ビジネスのリーダーからの信頼を築く。エキスパート・ジェネラリストを意図して育てる手を打つ組織は、必ずしも管理職の道に押し込まなくても、戦略的な視点を持つ技術者を育てるという成果を得られる。

<!-- All that said, despite the fact that we are clearly big proponents of Expert Generalists, there are downsides. Perhaps the greatest is that although we've found it possible to assess people for their Expert Generalist skill, it's a difficult task, often requiring intensive participation from known-capable Expert Generalists. Years on the job, quizzes, and certifications are much easier tests to administer (although we are cynical about how they relate to delivering value). -->

とはいえ、私たちが明らかにエキスパート・ジェネラリストの大の支持者であるにもかかわらず、欠点もある。おそらく最大の欠点は、評価の難しさである。エキスパート・ジェネラリストのスキルを評価することはできると私たちは分かっているが、それは難しい作業で、多くの場合、能力が確かだと分かっているエキスパート・ジェネラリストが集中的に関わる必要がある。経験年数を数えたり、小テストを課したり、認定資格を確かめたりするほうが、はるかに簡単である（それらが価値を届けることとどう関係するかについて、私たちは冷ややかに見ているが）。

<!-- An expert Generalist can spot patterns, connect the dots and have a perspective that the specialists might not. This insight often leads to a solution that might have stayed hidden -->

<figure style="text-align: center; color: #555; font-style: italic;">
<img src="https://martinfowler.com/articles/expert-generalist/Connect%20Dots.png" alt="" style="margin: 0 auto;" width="300">
<figcaption>エキスパート・ジェネラリストはパターンを見抜き、点と点を結び、スペシャリストが持たないかもしれない視点を持てる。この洞察が、隠れたままだったかもしれない解決策につながることが多い。</figcaption>
</figure>

<!-- A team full of Expert Generalists, but without particular skills for the central domains and platforms they are working on, will be less productive - at least until the Expert Generalists develop those skills. As we mentioned earlier, it's important to have someone with those deep skills on the team, who can either be specialist in that domain or an Expert Generalist who has that as one of the legs in their “T”. -->

エキスパート・ジェネラリストばかりで、取り組んでいる中心的な領域やプラットフォームについての特定のスキルを持たないチームは、生産性が下がる。少なくとも、エキスパート・ジェネラリストがそのスキルを身につけるまではそうである。先に述べたように、チームにはそうした深いスキルを持つ人がいることが重要である。その人は、その領域のスペシャリストでもよいし、それを「T」の脚の1本として持つエキスパート・ジェネラリストでもよい。

<!-- All in all, we've seen so many of our colleagues develop their Expert Generalist skill, without the name, and build upon it to be critical parts of successful technology and business initiatives. They are the people we have learned from, the people our clients go to with problems to solve and opportunities to exploit. Our hope with this article is that more people in our profession (and perhaps others) will start to recognize “Expert Generalist” as a first-class skill, and put more effort in describing its characteristics, how to assess it, and how to grow it. We believe that giving this skill proper recognition can do much to improve the practice of our profession. -->

総じて私たちは、多くの同僚が、その名前こそないまま、エキスパート・ジェネラリストのスキルを伸ばし、それを土台に、成功した技術やビジネスの取り組みの要となる存在になるのを見てきた。彼らは私たちが学んできた相手であり、クライアントが解決すべき問題や生かすべき機会を抱えて訪れる相手でもある。この記事を通じて私たちが望むのは、この職業の（そしておそらくほかの職業の）より多くの人が「エキスパート・ジェネラリスト」を第一級のスキルとして認め始め、その特性、評価の仕方、育て方を記述することにより力を注ぐようになることである。このスキルを正当に認めることは、私たちの職業の実践をよくするうえで大きな役割を果たしうると私たちは信じている。

<!-- ## Takeaways -->

## まとめ

<!--
- Expert Generalists share several key traits
- Curiosity
- Collaborativeness
- Customer-focus
- Favoring fundamental knowledge
- A blend of specialist and generalist skills
- Sympathy for related domains
- Teams should blend Expert Generalists with a few key specialists
- Expert Generalist skills are enhanced by LLMs
- Expert Generalists ensure complex tasks get done
- We need to treat Expert Generalist as a first class skill
- Evaluate people's skill as an Expert Generalist in hiring and promotion
- Develop training just as much as for specialist skills
-->

- エキスパート・ジェネラリストには、いくつかの鍵となる特性が共通している<sup id="tnref4"><a href="#tn4">訳注4</a></sup>
    - 好奇心
    - 協働性
    - 顧客志向
    - 基礎知識の重視
    - スペシャリストとジェネラリストのスキルの組み合わせ
    - 関連領域への共感
- チームは、エキスパート・ジェネラリストと少数の鍵となるスペシャリストを組み合わせるべきである
- エキスパート・ジェネラリストのスキルは、LLMによって強化される
- エキスパート・ジェネラリストは、複雑な作業を確実にやり遂げる
- エキスパート・ジェネラリストを第一級のスキルとして扱う必要がある
    - 採用と昇進で、人のエキスパート・ジェネラリストとしてのスキルを評価する
    - スペシャリストのスキルと同じだけ、研修を整える

<figure style="text-align: center;">
<img src="https://martinfowler.com/articles/expert-generalist/eg-all.png" alt="" style="margin: 0 auto;">
</figure>

---

<figure style="text-align: center;">
<img src="https://martinfowler.com/articles/expert-generalist/GitanjaliInCartoonForm.png" alt="" style="margin: 0 auto;" width="150">
</figure>

<!-- If you've enjoyed Gitanjali's illustrations for this article, you should check out her illustrated guides. They are written for impressionable 15 year-olds to convince them that technology isn't awful. (You're allowed to enjoy them if you're over 15 too.) -->

この記事のギタンジャリのイラストを気に入ったなら、彼女のイラスト付きガイドもぜひ見てほしい。感受性の強い15歳に向けて、技術はひどいものではないと納得してもらうために書かれている。（15歳を過ぎていても楽しんでかまわない。）

<!-- [Alan Turing](https://www.thoughtworks.com/en-gb/insights/blog/tribute-alan-turing) • [An illustrated guide to the Advanced Encryption Standard (AES)](https://www.thoughtworks.com/insights/blog/privacy/illustrated-guide-advanced-encryption-standard) • [Artificial Intelligence](https://www.thoughtworks.com/en-gb/insights/blog/illustrated-guide-artifical-intelligence) • [Autonomy](https://www.thoughtworks.com/en-gb/insights/blog/machine-learning-and-ai/illustrated-guide-autonomy) • [Complexity](https://www.thoughtworks.com/en-gb/insights/blog/emerging-tech/the-science-of-complexity) • [Green software engineering](https://www.thoughtworks.com/insights/blog/sustainability/illustrated-guide-green-software-engineering) • [Infrastructure as code](https://www.thoughtworks.com/insights/blog/continuous-delivery/infrastructure-as-code) • [Post-quantum cryptography](https://www.thoughtworks.com/insights/blog/emerging-tech/post-quantum-cryptography-illustrated-guide) • [Quantum Computing](https://www.thoughtworks.com/en-gb/insights/blog/quantum-computing-illustrated-guide) • [RSA Maths](https://www.thoughtworks.com/insights/blog/rsa-maths-worked-out) • [Secrets](https://www.thoughtworks.com/insights/blog/how-tell-secrets-test) • [Web3](https://www.thoughtworks.com/insights/blog/emerging-tech/web3-illustrated-guide) -->

[Alan Turing](https://www.thoughtworks.com/en-gb/insights/blog/tribute-alan-turing) • [An illustrated guide to the Advanced Encryption Standard (AES)](https://www.thoughtworks.com/insights/blog/privacy/illustrated-guide-advanced-encryption-standard) • [Artificial Intelligence](https://www.thoughtworks.com/en-gb/insights/blog/illustrated-guide-artifical-intelligence) • [Autonomy](https://www.thoughtworks.com/en-gb/insights/blog/machine-learning-and-ai/illustrated-guide-autonomy) • [Complexity](https://www.thoughtworks.com/en-gb/insights/blog/emerging-tech/the-science-of-complexity) • [Green software engineering](https://www.thoughtworks.com/insights/blog/sustainability/illustrated-guide-green-software-engineering) • [Infrastructure as code](https://www.thoughtworks.com/insights/blog/continuous-delivery/infrastructure-as-code) • [Post-quantum cryptography](https://www.thoughtworks.com/insights/blog/emerging-tech/post-quantum-cryptography-illustrated-guide) • [Quantum Computing](https://www.thoughtworks.com/en-gb/insights/blog/quantum-computing-illustrated-guide) • [RSA Maths](https://www.thoughtworks.com/insights/blog/rsa-maths-worked-out) • [Secrets](https://www.thoughtworks.com/insights/blog/how-tell-secrets-test) • [Web3](https://www.thoughtworks.com/insights/blog/emerging-tech/web3-illustrated-guide)

<!-- ## Footnotes -->

## 注釈

* 注釈はここに置かれる
{:footnotes}

<!-- 1: Kent Beck came up with the metaphor of [“paint drip people”](https://tidyfirst.substack.com/p/paint-drip-people), although a problem with this metaphor is that paint-drips aren't usually something we desire. “π-shape” at least admits two deeper skills, but again implies an arbitrary limit that doesn't work in practice. “Comb-shaped” implies many deeper skills, which is good, but it also implies they are all the same depth, which isn't true. -->

[^1]: ケント・ベック（Kent Beck）は[「ペンキの垂れ跡型の人（paint drip people）」](https://tidyfirst.substack.com/p/paint-drip-people)という比喩を考え出した。ただしこの比喩には、ペンキの垂れ跡はふつう望ましいものではないという問題がある。「π型」は少なくとも深いスキルが2つあることを認めるが、やはり実際には当てはまらない恣意的な上限を含意してしまう。「櫛型（Comb-shaped）」は深いスキルが多くあることを含意する点はよいが、それらがすべて同じ深さであることも含意してしまい、これは事実と違う。

<!-- 2: This also indicates how to tell if you don't have enough specialists on a team: measure how long it takes to answer questions. This follows [Reinertsen's advice](https://www.amazon.com/gp/product/1935401009/ref=as_li_tl?ie=UTF8&camp=1789&creative=9325&creativeASIN=1935401009&linkCode=as2&tag=martinfowlerc-20) to monitor queue sizes. -->

[^2]: これは、チームのスペシャリストが足りていないかどうかを見分ける方法も示している。質問に答えが出るまでにかかる時間を測ればよい。これは、待ち行列の大きさを監視せよという[ライナーセン（Reinertsen）の助言](https://www.amazon.com/gp/product/1935401009/ref=as_li_tl?ie=UTF8&camp=1789&creative=9325&creativeASIN=1935401009&linkCode=as2&tag=martinfowlerc-20)<sup id="tnref5"><a href="#tn5">訳注5</a></sup>に沿ったものである。

<!-- ## Acknowledgements -->

## 謝辞

<!-- Santosh Mahale helped shaping up this concept through many discussions. -->

Santosh Mahaleは、多くの議論を通じてこの概念を形にするのを助けてくれた。

<!-- Chris Ford urged us to add the section on why organizations need expert generalists. Andrew Thal, Andy Yates, Ankur Dang, Bilal Fazlani, Bill Codding, Bonifacio de Oliveira, Brandon Garlock, Chakrit Riddhagni, Dan Anthony, Fernando Kabas, Florian Sellmayr, Giles Edwards-Alexander, Jim Gumbley, Jimmy Nilsson, Kapil Dube, Kathy Gettlefinger, Ketan Soni, Lauris Jullien, Lovish Pahwa, Lucilene Breier, Michael Strasser, Michaël Le Barbier, Mushtaq Ahmed, Premanand Chandrasekaran, Rick Kick, Steven Peh, Sushant Joshi, Suzi Edwards-Alexander, Swapnil Phulse, Tex Albuja, and Vanessa Towers discussed drafts of this article on various email and chat channels. -->

Chris Fordは、組織にエキスパート・ジェネラリストが必要な理由の節を加えるよう勧めてくれた。Andrew Thal、Andy Yates、Ankur Dang、Bilal Fazlani、Bill Codding、Bonifacio de Oliveira、Brandon Garlock、Chakrit Riddhagni、Dan Anthony、Fernando Kabas、Florian Sellmayr、Giles Edwards-Alexander、Jim Gumbley、Jimmy Nilsson、Kapil Dube、Kathy Gettlefinger、Ketan Soni、Lauris Jullien、Lovish Pahwa、Lucilene Breier、Michael Strasser、Michaël Le Barbier、Mushtaq Ahmed、Premanand Chandrasekaran、Rick Kick、Steven Peh、Sushant Joshi、Suzi Edwards-Alexander、Swapnil Phulse、Tex Albuja、Vanessa Towersは、さまざまなメールやチャットのチャンネルでこの記事の草稿について議論してくれた。

<!-- ## Significant Revisions -->

## 主な更新履歴

<!--
* _02 July 2025:_ Published remainder of article
* _01 July 2025:_ Published working with specialists and LLMs
* _25 June 2025:_ Published Growing Expert Generalists
* _24 June 2025:_ Published Assessing Expert Generalists, added paragraph “The vertical stroke of a skill set...”
* _19 June 2025:_ Published remaining three characteristics
* _18 June 2025:_ Published first installment, with first three characteristics.
* _09 May 2025:_ started drafting
-->

* _2025年7月2日：_ 記事の残りを公開
* _2025年7月1日：_ スペシャリストとの協働とLLMの節を公開
* _2025年6月25日：_ 「エキスパート・ジェネラリストの育成」を公開
* _2025年6月24日：_ 「エキスパート・ジェネラリストの評価」を公開し、段落「スキル構成のTの縦棒が表すのは……」を追加
* _2025年6月19日：_ 残る3つの特性を公開
* _2025年6月18日：_ 最初の3つの特性を含む第1回を公開
* _2025年5月9日：_ 執筆開始

## 訳注

1. <span id="tn1"></span>リンク先は、キャシー・シエラの著書『Badass: Making Users Awesome』（O'Reilly Media、2015年）。2026年12月18日の時点で、訳者が調べた範囲では日本語版を確認できなかった。原書は[O'Reilly Online Learning](https://www.oreilly.com/library/view/badass-making-users/9781491919057/)に収録されている。 <a href="#tnref1">↩︎</a>
2. <span id="tn2"></span>マーチン・ファウラーは、記事の公開から8日後にウンメシュ・ジョシと出たThoughtworks Technology Podcastの回「[Why the tech industry needs Expert Generalists](https://www.thoughtworks.com/insights/podcasts/technology-podcasts/why-tech-industry-expert-generalists)」（2025年7月10日、英語、約43分）で、境界を越えるものを扱うときは境界の向こう側を少しのぞき、何が起きているかの感覚をつかむよう勧め、それを関連領域への共感を育てることだと述べている。 <a href="#tnref2">↩︎</a>
3. <span id="tn3"></span>プログラマブル・ロジック・コントローラ（Programmable Logic Controller）。工場の機械や設備を制御する専用のコンピュータ。 <a href="#tnref3">↩︎</a>
4. <span id="tn4"></span>マーチン・ファウラーは[訳注2](#tn2)のポッドキャストの終わりで、記事で挙げた6つの特性は、挙げうるすべてでも最良の6つでもおそらくなく、自分たちにとって筋の通った6つにすぎないとし、このスキルについての理解はまだ、ぼやけた絵に焦点を合わせようとしている段階だと述べている。 <a href="#tnref4">↩︎</a>
5. <span id="tn5"></span>リンク先は、ドナルド・ライナーセン（Donald G. Reinertsen）の著書『The Principles of Product Development Flow: Second Generation Lean Product Development』（Celeritas Publishing、2009年）。2026年12月18日の時点で、訳者が調べた範囲では日本語版を確認できなかった。 <a href="#tnref5">↩︎</a>
