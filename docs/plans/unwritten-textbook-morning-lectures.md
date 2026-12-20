# Editorial brief: unwritten-textbook-morning-lectures

この brief は、初稿ができた後に稿から起こした（2026-12-20）。初稿は別の場所で Claude が公開リポジトリの文書から書き、
著者が「続きを完成させて」と渡した。インタビューも議論もしていないので、台帳は無い。

Spine の確認: なし（通読で受ける）

Reader: channel contract の読者（検索・feed・Advent Calendar から来た engineer が、数秒で用途を理解し再現または判断できる）。著者の発言なし
Channel: Zenn（`articles/unwritten-textbook-morning-lectures.md`）。同じ本文を Qiita（Claude Code Advent Calendar 2026）に出し、EN 訳を Dev.to に出す（2026-12-20 著者指示）

Author's words:
- 稿についての著者の発言は、置き場所の指示だけ（2026-12-20「この記事の続きを完成させてQiitaの」「アドベントカレンダーに登録して、ZennとDevtoにも投稿して。」）
- 記録から（公開リポジトリ unwritten-textbook の README.ja.md、著者が公開した文）:「LLM と話せば、どんな分野もその場で分かります。」「一週間後、その概念を自分で使えるかと聞かれると、使えません。分かったことと、身についたことは別です。」「作者が 2026 年 10 月から毎朝受けてきた 80 回あまり」「アプリもサーバーもありません。中身は Markdown の決まりと小さな Python の道具だけです。」
- 記録から（GUIDE.ja.md の「まだ言えないこと」に当たる節）: 効果を測っていないこと、利用枠、main への直接の書き込み、確かめた範囲

Central thesis（実用 how-to。読者が得る判断則）: エージェントに毎日同じ仕事を続けてもらう仕組みは、アプリを作らなくても、CLAUDE.md と skill に置いた決まり・小さな道具・定期実行で組める。この記事は、その決まりのうち五つを実物で見せる。

Entry bridge: LLM と話せばその場で分かるのに、一週間後には使えない。分かったことと身についたことの差を、エージェントに埋めてもらう。

Figure plan: なし（内容 GO の後に決める。既定は図なし）

Spine（分ける。五つの決まりを並べ、各節は決まり 1 つと、その実物 1 件）:
1. 何を作ったか: 夜に書き、朝に届き、答え合わせで止まり、期日を付けて戻す。アプリは無い
2. 決まり 1: 届ける単位は一往復、答え合わせで止める（CLAUDE.md の原文と、実際のやりとり 1 件）
3. 決まり 2: 外れたら、まず問題の形を疑う（項目の一覧）
4. 決まり 3: 書いた文脈には作れない条件で読む検査の役（役の表、evals）
5. 決まり 4: 期日は記録から毎晩計算し直す（記録 1 行、Scheduler の設定）
6. 決まり 5: 定期実行は三つ、夜は二つに分ける（表、時刻の決まり）
7. 試し方（plugin の try、テンプレート）
8. 終点: まだ言えないこと（効果は測っていない、利用枠、main への書き込み、確かめた範囲）

Selected evidence（一次資料は公開リポジトリ unwritten-textbook の origin/main、2026-12-20 時点）:
- CLAUDE.md の原文 3 行: 決まり 1
- README.ja.md の実際のやりとり（概念工学の第 15 回）: 決まり 1
- CLAUDE.md の「外れの読み方」の項目: 決まり 2
- skill: night-run と evals/README.md の検査の役: 決まり 3
- tools/recall.py の Scheduler の設定と prep/recall.jsonl の形: 決まり 4
- SCHEDULE.md と skill: night-run の時刻の決まり: 決まり 5
- README.ja.md と plugin/skills/try/SKILL.md: 試し方
- GUIDE.ja.md: まだ言えないこと

Out of scope:
- この仕組みの学習観の議論（APPROACH.md）。記事は決まりの実物に絞る
- Anki や他の学習の道具との比べ（GUIDE の表）
- 弱点克服モード、テーマを掘る段取り、版の取り込み方
- 学習の効果の主張。測っていないので書かない
