# 第9回 解答

<!-- 宿題の結果を書きます。演習で試した質問や変更も、そのまま含めてかまいません。 -->

## 使った環境

- 使った環境：open-quri（手元のパソコン）
- 使ったモデル（open-quri のとき。トレースの `[versions]` の `model=`）： model=gemini-3.5-flash-lite

## 質問と判定

<!-- 必要なだけ行を足します。 -->

| # | 質問 | 判定（○・△・×） | 一言メモ |
|---|---|---|---|
| 1 |LLM-as-a-Judgeが使われる理由は？ |△ |回答が簡潔すぎる |
| 2 |前学習と事後学習の役割の違いは？ |△ |回答が簡潔すぎる |
| 3 |AI AgentにBashを使わせるのと関数呼び出しをさせるのとの比較をして |〇 |なし |

- 原因がありそうなところ（一言）：answer_ruleに解説の深さに対する記述がない
- 失敗の分類と件数：回答が簡潔すぎるが2件

## 変更と前後の比較

<!-- 実装・発展で書きます。基礎でも、演習の STEP 3 を行ったときは書いてかまいません。 -->

- 変えた 1 か所：answer_ruleに下記を追加
    "<answer_depth>\n"
    "Students use Quri to understand the material, not just to get a short answer, so explain "
    "thoroughly by default. For a conceptual question, cover what the concept is, why it holds "
    "or why it matters, a worked example or concrete case, and common misunderstandings. "
    "Where the course materials connect it to other topics in the course, point that out.\n"
    "Add depth through reasoning and examples, not by repeating points or adding unrelated "
    "background. The labeling rules still apply: any detail drawn from general knowledge "
    "rather than the materials must be marked as a general-knowledge supplement.\n"
    "For a simple factual question, give the answer first, then a brief explanation. "
    "For homework questions, put the extra depth into the concepts and steps, not the final answer. "
    "If the student asks for a short answer, keep it short.\n"
    "</answer_depth>\n\n"
  
- 比べた質問：１と２
- 変更前の回答（要点）とトレースの `prompt=`：
LLM-as-a-Judge（LLMによる評価）は、自身の評価セットの採点だけでなく、公開ベンチマークの採点やモデルの学習（RLAIFなど）、専門分野の評価といった様々な場面で活用されています。

LLM-as-a-Judgeが使われる主な背景や理由としては、以下のような点が挙げられます。

人間の代わりに効率よく評価できるため：手動による評価はコストや時間がかかりますが、LLMを用いることで大規模な回答や比較（MT-Benchなどでの2つの回答の比較）を自動的かつ高速に行うことができます。
人間の専門家と同程度の一致度が得られる場合がある：例えばMT-Benchのような比較タスクにおいて、引き分けを除いた場合、GPT-4などの強力なモデルによる判定は人間の専門家どうしと同程度（80％超）の一致度を示すことが分かっています。
一方で、LLM-as-a-Judgeの利用には順番や長さに関するバイアス、自己びいきの傾向、さらには自分で解けない難しい問題の誤判定といった限界や注意点も存在するため、採点基準（ルーブリック）を具体的に設計したり、必要に応じて人間と照合したりするといった工夫が重要視されています。

--- trace ---
[question]    LLM-as-a-Judgeが使われる理由は？
[tool call]   keyword_search(query="LLM-as-a-Judge")
[tool return] 5件
              2cdac206 第4回 講義資料       keyword 1.00  参考文献（1/3） - 補足 - 入門 - H. Husain & S. Sha …
              0af80c55 第4回 講義資料       keyword 1.00  LLMの採点が見逃しやすいもの：難しいケースと、穴を突く出力 4つ目は、LLMの …
              ab7fefa2 第4回 講義資料       keyword 1.00  やってみる①：採点基準を書く 「質」「正確さ」のような言葉を、「はい／いいえ」で …
              d1b532d2 第4回 講義資料       keyword 1.00  例①ベンチマーク：MT-Bench は、2つの回答を比べさせる - 多段の対話へ …
              fc712757 第4回 講義資料       keyword 1.00  LLM-as-a-Judge は、いろいろな所で使われている 自分の評価セットの …
[tool call]   vector_search(query="LLM-as-a-Judge 理由 メリット")
[tool return] 5件
              14654162 第4回 文字起こし資料 vector 0.82  話を戻して、LLMによるジャッジ、LLM-as-a-Judgeの注意点みたいなの …
              3a988a7b 第4回 文字起こし資料 vector 0.80  あと何分ぐらい使っていいんだっけ? 25分ぐらいかな? いいと思うんで、この後ま …
              a3be934b 第4回 文字起こし資料 vector 0.79  この事例自体覚えて欲しいというよりは、これ何がダメかと言うと、これ満足と判定する …
              3a988a7b 第4回 文字起こし資料 vector 0.78  あと何分ぐらい使っていいんだっけ? 25分ぐらいかな? いいと思うんで、この後ま …
              3036524b 第4回 文字起こし資料 vector 0.78  大丈夫ですか? 評価セットの十分性や改修後の扱い評価の原因特定LLM-as-a- …
[answer basis] grounded  申告 1 / 採用 1 / 外した 0
[citations]   第4回 講義資料
[answer]      533字  7.2秒  入力 15,655 / 出力 392 トークン
[versions]    model=gemini-3.5-flash-lite  prompt=e8bc154203bc
--- end trace ---
事前学習（Pre-training）の役割

内容： 大規模なデータを用いて、次に続く単語（トークン）を予測する学習を行います。
役割： 言語の基礎知識や世界観を獲得させます。ただし、事前学習だけのモデルは「文章の続き」を書く特性があるため、例えば「RAGって何ですか？」と聞かれた際に、質問に答えるのではなく「RAGとLLMの違いは？」「RAGの実装方法は？」といったよくある質問集の続きを返してしまうような挙動をします。
事後学習（Post-training）の役割

内容： 事前学習済みのモデルに対し、手本データを用いた教師あり学習や、人間の好みに基づく評価・強化学習などを行います（InstructGPTのプロセスなどが代表的です）。
役割： 新たな知識を大量に増やすというよりも、モデルの**「振る舞い（答え方）」**を変える役割を持ちます。事後学習を行うことで、モデルは単なる「文章の続きの予測」から、ユーザーからの「質問に適切に答える（指示に従う）」ような挙動に変化します。

--- trace ---
[question]    事前学習と事後学習の役割の違いは？
[tool call]   keyword_search(query="事前学習 事後学習 役割 違い")
[tool return] 5件
              143ad5e7 第二回　講義資料     keyword 1.00  振る舞いを変える方法は4種類 どれも答えを変えられる。 違いは何を変えるかと手間 …
              fad1daa9 第二回　講義資料     keyword 1.00  事後学習の前と後：同じ質問でも、ふるまいが変わる 事前学習だけのモデルは「文章の …
              8f9c03dd 第二回 文字起こし資料 keyword 1.00  ちなみに最近推論能力が高まったって言われますけれども、言語モデルが考えて正しい答 …
              2c7b91fb 第二回 文字起こし資料 keyword 1.00  あとはこれ、時間的に飛ばし、簡単にしますけども、入力の中の文書と指示を区別できな …
              f278b210 第6回 演習講義資料‗予習用 keyword 1.00  MCP サーバーを使うと、何が変わるか ツールを、エージェントの中から、別のプロ …
[answer basis] grounded  申告 2 / 採用 1 / 外した 1
              8f9c03dd-7f42-40fe-8767-9f57f5908527  表示可（visible）でない ID
[citations]   第二回　講義資料
[answer]      566字  3.4秒  入力 7,262 / 出力 424 トークン
[versions]    model=gemini-3.5-flash-lite  prompt=e8bc154203bc
--- end trace ---


- 変更後の回答（要点）とトレースの `prompt=`：
--- trace ---
[question]    ## LLM-as-a-Judgeが使われる理由は？
[tool call]   keyword_search(query="LLM as a judge")
[tool return] 5件
              61db34a8 第8回_講義資料       keyword 1.00  2/4 何を記録すれば、再現し、比べられるか？ 再現性の限界：同じ条件でも、出力 …
              1b0a4825 第8回_講義資料       keyword 1.00  変更の対象：重みから、答えを決めるもの全部へ MLOps では重みが主役だった。 …
              80ea88d4 第4回宿題資料        keyword 1.00  宿題の進め方（基礎・実装） 変えたことと、その結果（基準別の一致率・要確認の件数 …
              2cdac206 第4回 講義資料       keyword 1.00  参考文献（1/3） - 補足 - 入門 - H. Husain & S. Sha …
              0af80c55 第4回 講義資料       keyword 1.00  LLMの採点が見逃しやすいもの：難しいケースと、穴を突く出力 4つ目は、LLMの …
[tool call]   keyword_search(query="LLM-as-a-Judge なぜ")
[tool return] 5件
              c8dce537 第一回　事務アナウンス keyword 1.00  第1回 振り返り｜キーワードおさらい AIエンジニアリングは「総合格闘技」。 評 …
              56d8caab 第8回_講義資料       keyword 1.00  実践ガイド：リリース前のチェックリスト - 4／4 本番で、どう見張り、どう戻す …
              fc60c584 第8回_講義資料       keyword 1.00  実践ガイド：品質ゲートを作る手順 - 3/4 変更を、どう自動で止めるか？ -  …
              f4acd3f7 第8回_講義資料       keyword 1.00  3/4 変更を、どう自動で止めるか？ Coding Agent とゲート：通させ …
              f5736018 第8回_講義資料       keyword 1.00  なぜ評価を CI に入れるか：差分を読んでも、品質の変化は見えない 3/4 変更 …
[tool call]   keyword_search(query="LLMによる採点 柔軟性")
[tool return] 5件
              4bb716bd 第8回 演習資料_予習用 keyword 1.00  STEP 2：原因を run とトレースで切り分ける 何を変えたせいで、どこで落 …
              0e2a632f 第7回 講義・演習資料 keyword 1.00  仮想サーバーで構成する場合 Webの処理とアプリの処理を分け、それぞれの台数を負 …
              bf500f8e 第6回　講義資料      keyword 1.00  Bash vs 関数呼び出し Bash は何でも組み合わせられる。 その代わり、 …
              f8cfa4a6 第6回 講義資料_予習用 keyword 1.00  まず API と CLI を試し、画面操作は最後に考える 使える API やコマ …
              9d5a1ecb 第6回 文字起こし資料 keyword 1.00  まず左の図の中では、専用ツール17個あったところを、それを減らしてコマンド実行（ …
[answer basis] grounded  申告 1 / 採用 1 / 外した 0
[citations]   第8回 演習資料_予習用
[answer]      1,475字  7.4秒  入力 27,013 / 出力 952 トークン
[versions]    model=gemini-3.5-flash-lite  prompt=082299b89a73
--- end trace ---

### 変更後
結果　〇
メモ　なし
大規模言語モデル（LLM）などのAI開発における**「事前学習（Pre-training）」と「事後学習（Post-training）」**は、モデルを作り上げる上でそれぞれ全く異なる役割を持っています。

本講義（第二回講義資料・文字起こし）をもとに、両者の役割の違いを詳しく見ていきましょう。

1. 事前学習の役割
主な目的: 大量のテキストデータから言葉のパターンや世界に関する知識を網羅的に学習し、「文章の続きを予測する能力（基盤）」を作る。
仕組み: インターネット上の膨大なテキストなどを用い、「ある言葉の次にどの単語が来るか（次のトークンの予測）」をひたすら学習します。
役割の特徴:
言語のルールや、世の中のさまざまな知識をモデルにインプットする土台のフェーズです。
ただし、事前学習だけを行ったモデル（Baseモデル等）は、あくまで「文章の続きを書く」ことしかできません。例えば「RAGって何ですか？」と質問されると、質問に答えるのではなく「RAGとLLMの違いは？」や「RAGの実装方法は？」といった、よくある質問集の続き（続きそうな文章）を返してしまうという挙動をします。
2. 事後学習の役割
主な目的: 事前学習で蓄えた知識や基礎能力を活かし、**「人間の指示に従って適切に受け答えする（ふるまいを変える）」**ように調整する。
仕組み: 事前学習済みのモデルに対し、人間による手本や評価、自動採点などの仕組みを用いて、対話や指示遂行のスキルを教え込みます。主な手法として以下のようなものがあります。
SFT（教師あり微調整）: 人間が作った「質問と理想的な回答のペア（手本）」をまねさせ、根拠付きで丁寧に答える「型」を覚えさせる。
RLHF（人間フィードバックによる強化学習）: 複数の回答を人間が比較し、どちらがより分かりやすいかなどの好みを反映させて出力を洗練させる。
RLVR（自動採点による強化学習）: 機械で正誤を判定できる課題（コードのテストなど）を解かせ、正しい出力を増やすことで推論能力などを鍛える。
役割の特徴:
新たな知識を大量に暗記させるというよりも、「答え方」や「ふるまい」を正す役割が中心です（そのため、比較的小規模なパラメータのモデルでも、適切な事後学習を行うことで巨大な事前学習モデルより優れた対話性能を持つことがあります）。
まとめ（違いの対比）
項目	事前学習 (Pre-training)	事後学習 (Post-training)
主な処理	大規模データを用いた「次のトークン（単語）の予測」	手本の模倣、人の好みによる比較、自動採点など
モデルの出力挙動	文章の続きを書き続ける（質問に直接答えない）	質問の意図を汲み取り、適切に回答・対話する
果たす役割	言語の基礎知識や世の中の情報をモデルに蓄える	人間の指示に従う「型」や「受け答えの作法」を身につけさせる
--- trace ---
[question]    事前学習と事後学習の役割の違いは？
[tool call]   vector_search(query="事前学習 事後学習 役割 違い")
[tool return] 5件
              fad1daa9 第二回　講義資料     vector 0.77  事後学習の前と後：同じ質問でも、ふるまいが変わる 事前学習だけのモデルは「文章の …
              dab4bda7 第二回 文字起こし資料 vector 0.76  あとはこの辺も補足ですけれども、知ってる人の方が多いかもしれないですけども、よく …
              8f9c03dd 第二回 文字起こし資料 vector 0.75  ちなみに最近推論能力が高まったって言われますけれども、言語モデルが考えて正しい答 …
              3dc27aa6 第二回 文字起こし資料 vector 0.73  こういった基本的な性質のもとに非常に大規模になってきてますっていうのが、昨今のA …
              a0393a56 第二回　講義資料     vector 0.73  事後学習の具体例：何を見せて、何を増やすか 同じ講義チャットボットでも、手本・人 …
[answer basis] grounded  申告 5 / 採用 2 / 外した 3
              dab4bda7-d068-42de-8486-9e59c84f8500  表示可（visible）でない ID
              8f9c03dd-7f42-40fe-8767-9f57f5908527  表示可（visible）でない ID
              3dc27aa6-e848-44ff-bddd-480f86038fa7  表示可（visible）でない ID
[citations]   第二回　講義資料 / 第二回　講義資料
[answer]      1,402字  7.9秒  入力 7,795 / 出力 997 トークン
[versions]    model=gemini-3.5-flash-lite  prompt=082299b89a73
--- end trace ---

- 違い（変わらなかった場合も、そのまま書く）：１と２に関しては明確に回答が詳細になり求める形になった

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 / 実装 / 発展
- 仮説（実装・発展）：
- 結果（発展は、秒数かトークン数の前後も）：
- 気づき・疑問：
