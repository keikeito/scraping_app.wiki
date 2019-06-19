# Mandatory Questions

##  1. Describe your ideal development process. How do you want to work on a daily, weekly and monthly basis? How do you want to work with other developers and project stakeholders? What tools and utilities do you prefer to use personally and as a team.

### 理想的な開発プロセス
スピードと品質を担保しながらニーズを汲み取った開発スタイル(DevOps)
### なぜか
競争が激しい市場環境の中で、いかに早く製品・サービスにニーズを反映するかが重要だから。
### どうやって実現したいか
* 作業ミスや作業品質のバラつきが生じやすい属人的な要素をなくすことが必要。
* ビルド、デプロイ、テスト、リリースのデプロイメントパイプラインを標準化、自動化すること。
* また、リリース後にユーザーからどのような反響があり、それをどうサービスに取り入れていくかをビジネスサイドと連携していくことが重要だと思います。

### 好むツールとユーティリティ
Git,GitHub,IntelliJ IDEA,RubyMine,RSpec,Docker, Slack

***

### Ideal development process
Development style (DevOps) that captures user needs while securing speed and quality.
### Why
Because it is important how quickly products and services reflect needs in a highly competitive market environment.
### How to achieve this ideal development process.
* It is necessary to eliminate personal factors that are prone to work errors and work quality variations.
* Standardize and automate build, deploy, test and release deployment pipelines.
* Also, I think it is important to work with the business side to know what kind of response has been received from users after the release and how to incorporate it into the service.

### Preferred tools and utilities
Git,GitHub,IntelliJ IDEA,RubyMine,RSpec,Docker, Slack

## 2. What distinguishes a great software developer from a good one? What do you do on a regular basis to attain and maintain those qualities?

優れたソフトウェア開発者以下の能力があると思っています。
* 解決したい問題に合わせて適材適所の技術をつかうこと。
* メンバーがやりたいこと、サービスの方向性を正しく理解する。
* 他者を巻き込みながらユーザーの二ーズを把握した開発、改善ができること。

私は以上の能力獲得するために以下のことをしています。
* 適材適所の技術を使用するためには、幅広い知識が必要だと思います。そのため私は常に新しい知識の獲得に努めています。
* オフライン、オンラインでの意思疎通の仕組みを構築することで、様々な部門と連携し方向性を定期的に確認しています。
* 定量的、定性的データといったユーザーの反応を基に仮説の立案、検証をおこなうことで、ニーズの把握をしています。


***
I think that there is less ability than a good software developer.
* Use the right person in the right place according to the problem you want to solve.
* Understand exactly what members want to do and the direction of the service.
* Being able to develop and improve the needs of the user while involving others.

I do the following to gain more abilities.
* I think you need a wide range of knowledge to use the right technology. Therefore I always try to acquire new knowledge.
* By establishing an offline and online communication system, we regularly check the direction in cooperation with various departments.
* We identify needs by drafting and verifying hypotheses based on user reactions such as quantitative and qualitative data.

## 3.What are the most important things to look for when reviewing another team member's code
 テストがしやすく、可読性が高いコードであるかを最も重要とします。

***
The most important thing is whether the code is easy to test and highly readable.

## 4.When you're not writing code, what do you do for fun?
新しい知識、他人の考え、価値観を得ることや新しい体験をすること

***

Getting new knowledge, thinking of others, values, and new experiences

## 4. In what way would you be a great addition to the team? In other words, tell us anything about yourself that you'd like us to know.

ビジネスの関心ごとを正しく理解し、発展性、柔軟性の優れた疎結合のシステムを開発することができます。
DDDの開発経験を持っていること。
また、広告運用を中心としたWebマーケティングの実務経験で得た、顧客への解像度をあげることで、ユーザー目線で常に考え、必要な機能なのか、より良い実現手法はないのかを考えることが出来ます。
SPAやマイクロサービスの流行の中、RESTful API設計/開発/テスト/リリースの経験があること。
私は、今までのJava,Rubyの言語を軸に様々な言語に触れてきたため、キャッチアップ能力が高いこと。
また現在、Vue.js,Swiftの言語習得したいと考えています。

***
I can correctly understand each business interest and develop a highly flexible, flexible, and loosely coupled system.
I have DDD development experience.
In addition, by raising the resolution to the customer gained from the practical experience of WeB marketing focusing on advertisement operation, it is possible to always think from the user's perspective and think whether there is a better function or a necessary function.
I have experience in RESTful API design/development/test/release in the trend of SPA and microservice
Because I have touched various languages centering on the previous Java and Ruby languages, I have a high ability to catch up. I also want to learn the language of Vue.js, Swift now.

# Choose Your Own (Three) Questions

## 1. What is the difference between a queue and a stack?
データ構造に違いがある。
queueは、最初に入れたデータを最初に取り出すデータ構造FIFO（First In First Out、先入れ先出し）
stackは、タックは最後に入れたデータを最初に取り出すデータ構造LIFO（Last In First Out、後入れ先出し）


***

There is a difference in the data structure.
the queue is a data structure FIFO (First In First Out) that first fetches the data entered the first
stack is a data structure LIFO (Last In First Out) where tuck first fetches the last data entered

## 2. What is MVC and when would we consider using it?
MVCはモデル、ビュー、コントローラーの3つのパッケージが存在するレイヤ構造パターン。
3つのパッケージには役割があり、その役割別にコードを記載する。
モデルレイヤには、ドメインロジックと技術的なロジックを実装する。
コントローラーレイヤには、モデルとビューを操作して任意の処理を実行する責務を持つ。
例えば、HTTPなどの入力を受け取りモデルレイヤ、ビューエリアが利用可能な値に変換する、モデルを操作する。
ビューエリアは、HTML, JSON など、サーバの出力に関するロジックを実装する責務を持つ。

***
MVC is a layer structure pattern in which three packages of model, view, and controller exist.
The three packages have roles and write codes for each role.
In the model layer, implement domain logic and technical logic.
The controller layer is responsible for manipulating the model and view and performing arbitrary processing.
For example, it manipulates a model that receives input such as HTTP and converts it to a model layer, a view area can use available values.
The view area is responsible for implementing the logic related to the output of the server, such as HTML, JSON, etc.

## 3. What is a regression test?
コードを修正した際に、以前まで正常に機能していた部分に不具合や影響が出ていないかを検証するテストのこと。

***

Regression test is a test that verifies that when you modify the code, there are no problems or effects in the parts that previously worked properly.

