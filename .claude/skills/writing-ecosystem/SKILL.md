---
name: writing-ecosystem
description: 人間向け記事・エッセイ・ブログポスト・ニュースレターの唯一の執筆 orchestrator。project の publication channel contract を読み、中心命題 1 つの editorial brief、記事の線、証拠の選択と除外、構成、執筆、観点別レビュー、著者の内容 GO、タイトル、quality-gate までを統括する。Use when — 「この記事を書いて」「このテーマでエッセイにして」「原稿の論点を一つに絞って構造改稿して」のような新規執筆・全体改稿・全文の別 channel 展開。NOT for — 一文や段落だけの翻訳（→ prose-translation）、title だけ（→ headline-craft）、SNS の告知・断片（→ social-post）、公開 thread 返信（→ public-comment）、AI 向け docs、README、paper、媒体固有の公開操作。
compatibility: Designed for Claude Code (or similar agent products). Orchestrates the review agents under <project>/.claude/agents/.
user-invocable: true
origin: shimo4228
---

# writing-ecosystem — 人間向け執筆の手順

人間読者向けコンテンツ（記事・エッセイ・ブログポスト・ニュースレター）を書く手順と、関わる skill・agent の
役割分担の正本。

**書き始める前に `~/MyAI_Lab/writing/.claude/rules/writing-principles.md`（執筆の背骨: 著者の方針と原理 7 本）を読む。**
この repo で作業していれば rules として常駐しているが、別 repo からの `--add-dir` や他 skill からの参照では載っていない。
判断は背骨から導き、本 skill は手順・役割・受け入れの規律だけを持つ。

## Scope

**人間 primary のコンテンツのみ扱う**。AI-facing ドキュメント（`llms.txt` / `llms-full.txt` / FAQ ページ等）には `llms-txt-writer` skill を使う。audience 判定と役割分担は `llms-txt-writer` skill の SKILL.md の「Audience Separation: Human vs AI」節を読む。

媒体名・語尾・frontmatter・文字数・reviewer 構成・公開 command は channel contract が持つ。記事全体を
扱う task では最初に
`<project>/.claude/rules/*.md` の **publication channel contract** を読み、対象 path を 1 channel
へ解決する。contract が無い、または複数 channel に一致する場合は推測せず停止する。

執筆時の規範は、背骨の rule・local contract・本 skill の手順だけである。ADR と memory は経緯と事例の記録で、
規範は背骨に一本化してある。過去セッションを素材にするときは `session-theme-mining` が選んだ一次
pointer、`collect-context` が作る evidence dossier の順に限定して受け取る。

---

## Ecosystem Map

執筆関連コンポーネントの役割分担。どの phase で誰が何を持つか。

| フェーズ | コンポーネント | 軸 | トリガー |
|---------|---------------|-----|----------|
| **Theme discovery** | `session-theme-mining` skill | Claude / Codex 履歴横断から 0〜3 件の同格な問いを発見し、著者の選択で止まる | 執筆スコープがまだ決まっていないとき |
| **Pre-write** | `collect-context` skill | 素材収集と証拠台帳（Claims Register / 一次・⚠未検証の tier）。編集判断はしない | 執筆前に素材を集めるとき |
| **Interview / 議論** | `.claude/skills/article-interview/SKILL.md`（記録のある稿）/ 本 skill §2b の議論（考えが材料の稿） | 著者に聞くか議論し、台帳を dossier 末尾に書き、方向を著者が選ぶ。構成・題・命題は出さない | 素材集めの後、brief の前 |
| **Write** | 本 skill「editorial brief と執筆フロー」 | 中心命題・記事の線・証拠選択・構成・執筆 | 初稿・改稿 |
| **Title** | `headline-craft` skill | 「開かせる一行」の候補生成と、本文から切り離した初見読み・約束の監査 | 著者の内容 GO 後、quality-gate の前 |
| **Review: 観点別** | `review-structure` / `review-certainty` / `review-explanation` / `review-prose` / `review-conventions` agent | 構造・確度・説明と証拠・文章と語・規約を 1 観点ずつ。総合評価は出さない | 1 段目（初稿）に構造・確度・説明、2 段目（1 段目の処分を反映した版）に文章と語・規約（全 channel） |
| **Review: 初見明瞭性（cross-model）** | Codex plugin の `codex:codex-rescue` agent（読み取り専用、checklist は `prose-clarity-reviewer` agent） | brief を持たない読み手に見えるもの: 語の読み取り表（本文の語を、本文からどう読んだか）・第一画面・内部文脈依存・遠い後方参照・時間の逆行・編集のメタ発言・直訳調と、矛盾・カテゴリのすり替え・帰属の誤り | 初稿のレビュー時（1 段目） |
| **Review: 事実** | `fact-checker` agent | 事実主張の Web 検証と、code / path / 出力のローカル照合 | 初稿のレビュー時（1 段目） |
| **Acceptance** | `quality-gate` skill | local contract の reviewer verdict と機械検査を集約 | 公開直前 |
| **Publish** | project-local publishing skill | platform API / UI / schedule / corpus 更新 | 著者 GO 後 |
| **Overlay** | `<project>/.claude/rules/*.md` | チャンネル固有の事実・配線 | プロジェクト内作業時のみ |

flow の外へ route する先は末尾の Related。

## Canonical workflow

### 1. Route and discover

local contract から出力 channel を決める（この稿の読者は §2b で著者に聞く）。テーマ未選択なら `session-theme-mining` が
0〜3 件の同格候補を出し、著者の選択で止まる。選択済みの問いは §2 へ進む。テーマ候補は同格のまま
著者に渡し、選ぶのは著者である。

### 2. Collect, interview, then brief

方向は著者へのインタビューか著者との議論から見つけ、著者が選ぶ。構成・plan・節表は、方向が決まって brief を書くまで作らない
（材料から先に骨組みを作ると、対話がその骨組みの確認になる）。

**2a. 集める。** 過去セッションや複数 repo の記録を素材にするときは `collect-context` で evidence dossier を作る
（`fact-checker` に渡す台帳になる）。dossier は lookup material であり、本文へ全部入れる coverage checklist ではない。
記録の無い稿（考えが材料のエッセイ、外部の言説への意見、まだ実装していない仮説）は 2a を飛ばし、2b から入る。
「〜をやった話」なら記録がある、「〜と思っている話」なら無い。

**2b. 聞くか、議論する。** 入口は稿の材料で決まる。台帳はどちらの入口でも `article-interview/references/ledger.md` の形で、
dossier 末尾の `## インタビュー` 節に書く（dossier が無ければ `drafts/article-context_<slug>_<date>.md` に節だけのファイルを作る）。
方向は著者が選ぶ。

- 記録のある稿（「〜をやった話」）は `.claude/skills/article-interview/SKILL.md` を読み、その手順で著者に聞く。dossier の
  path を持って入る
- 考えが材料の稿（2a を飛ばす稿）は議論から入る。orchestrator は著者の発言に、自分の読み・隣の話題・仮の場面を返して
  話を広げ、著者がそれを直す言葉を待つ。読みは暫定の形で出す。答えの出ない問いは答えを求めず、出なかったことを台帳⑤に
  書く。聞き手が出した読みは台帳④に `〔聞き手〕` を頭に付けて書き、著者が自分の語で受け直したら、その語を①に書く。
  素材になるのは①に入ったものだけで、`〔聞き手〕` のまま残った読みは brief の Out of scope に置く。議論の間は構成を出さない。
  著者の合図があるか、著者の受け直しに新しいものが出なくなったら、①に入った語だけで理屈の段を並べて見せる。段は方向の
  候補で、節には割り付けない。著者が残した段を台帳⑥の選んだ方向に、外した段を捨てた方向に書き、逆の確認
  （「私が拾えていない別の中心はありますか」）を 1 回だけ聞く。著者が `/article-interview` を呼んだときは、その手順で聞く

方向が決まったら、どちらの入口でも `article-interview/SKILL.md` の「読者の二つの問い」を聞き、答えを台帳③に書く。

どちらの入口でも、著者が「これは記事にしない」と言ったら、台帳⑥の「書かない」にその発言を書いて止まる。brief は書かない
（見送りは方向の選択の一つで、台帳に残せば次に同じ題材が挙がったときに読める）。

session-theme-mining で選ばれた問いと dossier の Claims は聞き手の準備で、方向の材料ではない。方向（何を問う記事にするか）は
orchestrator が代わりに決めない — 候補が複数あるときは同格で並べ、著者が選ぶ。

**2c. 差分を集める。** 選んだ方向で要るのに dossier に無い出来事（著者が語った出来事を含む）を、`collect-context` で
足す。稿が外部言説に対する新規性を主張するときは、選んだ方向の同型の主張だけを skill: `search-first` で調べ、結果を
brief の Out of scope か Entry bridge へ入れる。広い調査が要るときは Deep Research の prompt を書いて著者に渡す
（著者が別ツールで実行し、結果を会話に貼る）。経験の報告では命題が外部言説との差分に依存しないので、この調査は要らない。

**2d. brief。** 台帳と dossier から次の **editorial brief** を `docs/plans/<slug>.md` に書く（reviewer の dispatch prompt に
この path を渡す）。著者に確認を求めるのは Spine で、その前に Reader と Change を 1 行ずつ置いて見せる。
他の欄は台帳と dossier から埋める — 方向は 2b で著者が選んでいる。著者が Spine を見ずに「書いて」「レビューに回す」と言ったら確認を取らずに進み、処分記録の冒頭に
「Spine の確認: なし（通読で受ける）」と書く（Reader か Change が `〔仮〕` のままなら、通読に渡すメッセージの頭でその 2 行を見せる）。進め方の plan が要るときは brief の後に書く。

```markdown
Reader: <誰に読んでもらうか。台帳③の著者の原文。著者の答えが無ければ、台帳から仮に決めて頭に〔仮〕を付ける>
Change: <読み終えた Reader が、前と違って何を考えるか・言うか・するか。台帳③の著者の原文、無ければ〔仮〕。命題をこれに合わせて曲げず、本文では説かない>
Channel: <local contract の channel>
Author's words: <台帳①からの転記だけ。要約・言い換えをしない（reviewer が確度をこの欄と照らす）。記録（ログ）から採った発言は「記録から（session id）」と分けて書く>
Central thesis: <台帳⑥で著者が選んだ方向を、この原稿が成立させる命題一文にしたもの。必ず一つ。確度は Author's words のまま（背骨 1）>
Entry bridge: <読者の出発点から、なぜ中心命題を考える意味があるかが伝わる場面・観察・問いを1〜2文で。台帳②から、Reader の出発点につながるものを選ぶ。既定は 1 件目>
Figure plan: <内容 GO の後に埋める。節 → 形（対比 / 流れ / 階層 / 2 軸 / 並列）→ 図の有無。並列は list のまま>
Spine: <記事の線。形は題材から選ぶ（因果を追う / 比べる / 分ける / 問いを開いたまま進む。背骨 3）。段を順に書き、終点は著者の判断（決めたこと・決めなかったこと）。材料は台帳①②④と orchestrator の展開で、台帳の番号を段に割り付けない。2026-11-21 より前の brief では Causal spine>
Insider terms:
- <本文に残す内輪の語か前提>: <出どころ> → <読者の語・定着名に替える（替える語）/ 残して、初出で何を指すかを書く（その 1 句）>
Selected evidence:
- <evidence id>: <記事の線での役割。台帳②の出来事との対応>
Out of scope:
- <先頭に台帳⑥の捨てた方向、⑤の入らないと言われた記録。次に面白いがこの命題を進めない論点と、著者が学んで知っているが命題がその語なしに進む概念・学説（背骨 7）。記録や計測で確かめられる推論は、ここへ落とす前に著者へ聞く（背骨 4）。著者が通読で捨てた段落は聞き直さずに置く>
```

Insider terms は、内輪の語と前提（対話や学んだ分野の中で意味が決まったもの）の扱いを書く欄で、書く前に作る — 著者も書き手も、
意味を知っている語では読み直しても止まらない。読者が何を知っているかは推測せず、出どころで拾う。Central thesis・Entry bridge・Spine・
Author's words の語と前提から、次に当たるものを全部挙げる: 対話・台帳・dossier で生まれた呼び名・短縮・言い回し（聞き手が作ったものを含む）/
対話で既知として扱った固有名と出来事 / 学んだ分野の語で、channel の読者の界隈の定着名でないもの / 対話で合意しただけの前提。
既定は外して Out of scope に置く（背骨 7）。聞き手が作った言い回しは残さず、著者の語か定着名で言う。残すのは、命題がその語なしに
進まないものと著者の重要語（台帳①の ★）で、この欄に 1 件ずつ書く。読者の界隈の定着名は載せず、説明も足さない（背骨 2）。

Entry bridge は既存の疑問への接続と、新しい疑問が
生まれる入口の両方を含む。著者の体験も、その問いの意味を読者へ伝えるなら入口になる。

`〔仮〕` の Reader と Change は、著者が見るまで、文を削る・残す理由に使わない。Reader が何を知っているかは推測で足さない。

実用 how-to では central thesis を「読者が得る一つの成果または判断則」としてよい。得られる成果を本文で言うことは、Change を説くことに当たらない。

### 3. Outline and draft

導入は Entry bridge の場面・観察・問いで開く。場面で開く稿も、第一画面のうちに何についての稿かを言う。執筆理由や背景は、
読者を場面に置いた後に、その場面が要る分だけ書く。読者が共有していない前提は本文で補う。補う前に、その前提を要る語ごと外せるかを見る（背骨 7）。
内輪の語と前提は brief の Insider terms の処置のとおりに書き、書いている間に対話や台帳から持ち込んだものは、同じ決まりで外すか
Insider terms に足す。各 load-bearing section に Spine 上の役割を
一つだけ割り当て、採用 evidence を紐付ける。並列の agenda を節として足さない。語・節の切れ目・時間・
証拠の置き方は背骨の 2・5・6 に従う。本文は orchestrator の文章で書く。brief の Author's words と台帳は素材で、
答えの順や言い回しをなぞって並べない（背骨 2・4）。読者を入れる場面、節の順、例、機序の説明は orchestrator が組み立て、
記事の線の各段を自分の推論で展開する（声と強さは背骨 1: 評価の語は足さず、機序は支えのある範囲で断定する）。
台帳①に ☆（著者が驚いた・面白がった発言）がある所は、何に対してか（何が予想と違ったか）と一緒に、発言の強さのまま書いてよい。
機序の説明に畳んで消さない。☆ の無い所に足さず、強めない（背骨 1）。
著者や orchestrator の側で起きたこと（調べ直した経緯、記録の訂正、作業の順）は、Reader に要るかを問うてから入れる。著者の実感と
☆ の発言は、この問いで落とさない。
「ここで」「こうして」のような道案内を等間隔に置かない。執筆中に別の中心命題が現れたら混ぜずに停止し、editorial brief を
再確認する（背骨 4）。out-of-scope は本文から外す — `details` に押し込むと、読者には本文の一部として届く。

翻訳は `prose-translation` を使い、承認済み central thesis、spine、selected evidence、
out-of-scope を保持する。翻訳先の local contract へ route し直す。

### 3.5. Persona read（著者が頼んだときだけ）

既定の flow には入れない。著者が頼んだときだけ skill: `persona-read-loop` の article preset で回し、読み手の人選は
その skill が持つ。記録は `drafts/<slug>/persona/` に置く（経緯: ADR-0015 の 2026-11-14 注記）。

### 4. Review and content GO

レビューは 2 段で、粗い観点から先に当てる。1 段目は初稿に、構造・確度・説明の観点別レビュー 3 本・`fact-checker`・初見の読みを
1 回ずつ並列に回す。1 段目の処分を反映したら、2 段目の前に引き算の読みを 1 回入れて、命題を進めない文を削る。2 段目は、
その版に、文章と語・規約の観点別レビュー 2 本と語の自然さの読みを
1 回ずつ並列に回す（語・表記・規約は、段落が削られ文が書き直された後の版でしか確かめられない）。著者が通読するのは、
2 段目の処分も反映した稿である。
1 段目に渡した版は `drafts/<slug>/review.md` に、2 段目に渡した版は `drafts/<slug>/review-2.md` に写して残し、処分記録の冒頭に
その path を書く（report の行番号は、その段に渡した版の行を指す）。稿はこの後も著者の通読で
動くので、写しは「どの版への report か」を残すためのもので、構造を止める宣言ではない。写しと処分記録の組は、reviewer を
変えるときに replay して確かめる材料になる。レビューの前に命題が動いたら、brief を書き直してから渡す（reviewer は brief を照合の
相手にする）。

**観点別レビュー。** 1 段目が `review-structure`（構造）・`review-certainty`（確度）・`review-explanation`（説明と証拠）、2 段目が
`review-prose`（文章と語）・`review-conventions`（規約）。各 agent は自分の観点だけを見て、総合評価を出さない（共通の約束は
[`references/review-output-format.md`](references/review-output-format.md)）。観点を一つの agent にまとめると、観点どうしと全体の
判断が滲む（eval-foundations 原則 5）。記事全体の判断は著者の通読が持つ（原則 4）。dispatch prompt には稿の path、channel、
承認済み brief の path、dossier の path（末尾の `## インタビュー` 節が確度照合の一次資料）、AI が本文を生成したかを書く。
同じ段の agent には同じ文面を渡し、ほかの agent の結果は渡さない。全 channel で 5 本を回す（channel の違いは各 agent が contract の該当行から読む）。

**事実。** `fact-checker` の dispatch prompt には証拠台帳と一次資料の path（repo、出力ファイル）を名指しで渡す — code / path / 出力の
照合はこの agent が持ち、観点別レビューは判断だけを持つ。著者の発言から来た文でも、外の世界についての一般的な事実（用語の対応、
分野の定説、歴史）は照合の対象に入れる（2026-11-21 の稿で対象から外し、4 か所が通読まで残った）。

**初見の読み。** Claude と別系統のモデルが担う — 同じ系統の reviewer は orchestrator と同じ所を読み飛ばす（原則 3）。
Codex plugin（openai/codex-plugin-cc）の `codex:codex-rescue` agent を background で起動し、[`references/first-contact-read.md`](references/first-contact-read.md)
の文面をそのまま渡す（文面を毎回組み立てない。原則 8）。central thesis・spine・成功基準は渡さない — 答えを持って読むと
「何をしたのか分からない」を検出できなくなる（経緯は ADR-0013）。Codex は checklist の前に、語の読み取り表（本文の語を挙げ、
本文から読んだ意味と手がかりの文を書いた表）を返す。orchestrator はそのうち brief の Insider terms と台帳①の ★ の語、「手がかりなし」
「取れない」の語を、台帳にある著者の意味と照らし、1 語ずつ「当たり / 外れ / 手がかりなし」を処分記録に書く（「取れない」は外れに数える。Codex に brief は渡さない）。
中継役の agent が返ってこないときは、Codex 側の結果を
`node ~/.claude/plugins/cache/openai-codex/codex/*/scripts/codex-companion.mjs status` → `result <job-id>` で取り出す。
Codex が使えないときは Claude で代替せず、処分記録に「別系統の読み: なし（理由）」と書き、通読に渡すメッセージに 1 行で添える
（同じ系統で埋めると、別系統の読みがあったように見える）。

**引き算の読み（JP 稿）。** 1 段目の処分を反映した稿を、削ることと移すことだけを見る読み手に 1 回読ませ、候補を
orchestrator が処分してから 2 段目に渡す。1 段目の指摘は足す向きに働くので、反映した直後の稿がいちばん長く、言い直しが多い
（2026-12-27 の稿では、ここで削った分がおよそ 23% あった）。字数の目標は置かず、削った文は処分記録に残して著者が戻せるようにする。
文面と回し方は [`references/subtraction-read.md`](references/subtraction-read.md)。

**語の自然さの読み（JP 稿）。** 2 段目に渡した版を、Codex と Claude に同じ文面で
語の使い方だけを 1 回ずつ読ませ、両方の候補を合わせて処分する。観点の多いレビューは語の転用を読み流し、語を列挙しても
拾えるのはその周りだけになる（2026-11-23、「段」「読み」がレビュー 5 本を通って通読まで残った。観点を語に絞った例なしの
文面なら、Codex も Claude も「段」を拾った）。文面と回し方は
[`references/word-naturalness-read.md`](references/word-naturalness-read.md)。

採用した指摘は段ごとに orchestrator が反映し（回数と戻り条件は下の処分規律）、out-of-scope が本文へ戻っていないことと、
2 段目の処分を確認してから著者が本文を通読し、**内容 GO** を出す。通読に渡すメッセージには、レビューに従って著者の語を
動かした箇所を添える（下の処分規律「著者の語を動かした直し」）。内容が確定するのはこの GO であり、タイトル作業はその後に置く。
GO の時点で、通読の指摘数と、そのうちレビューが先に挙げていたのに orchestrator が処分で落とした件数を
[`evals/read-through-log.md`](evals/read-through-log.md) に 1 行足す（全 channel。下の処分規律の「処分の偏りを見張る」）。

図は内容 GO の後に起こす（brief の Figure plan をここで埋める。形の選び方と手順は channel ごとに決まる — Zenn は `zenn-format` の Figures、
note / Substack のエッセイは [`references/essay-figures.md`](references/essay-figures.md) の静止画の図。
図の規約を持たない channel では Figure plan は「なし」と書く）。
図の文字と本文の差分だけを `fact-checker` に回し、図を足した稿は著者がもう一度通読する。図と、
それに添える alt や直後の 1 文の追加は構造変更ではないので、この通読は確認であり、内容 GO とタイトル選択は
やり直さない。

#### 指摘の処分規律

このレビューと処分規律を改修するときは、先に skill: `eval-foundations`（判定と eval の共通の原則）を読む。

- **CRITICAL の意味**: 読者への約束・事実・中心命題を壊すもののみ。規約と運用実態の衝突は
  CRITICAL でなく「裁定要求」として報告し、裁定者は著者
- **裁定の書き戻し**: 裁定結果は memory でなく channel contract に書く（fresh-context reviewer に
  届く唯一の層）。著者が同種指摘を 2 回却下したら、その場で contract の該当行を更新または削除する
- **表記の持ち越し**: 稿の中の表記ゆれをどちらかに決めたら、channel contract の「表記」の表に 1 行足す（次の稿の reviewer と翻訳に
  届く唯一の層）。著者が通読で表記を直したときも足す
- **著者の通読指摘は種類への指摘**: 1 箇所を指摘されたら、同じ型を全文から探して直す
- **レビューの回数**: 観点別レビュー 5 本・初見の読み（Codex）・引き算の読み・語の自然さの読みは 1 本の稿に各 1 回（1 段目は初稿に、引き算の読みは 1 段目の処分を反映した版に、2 段目は引き算の処分も反映した版に）。
  2 段目は 1 段目の反映を確かめる読みではなく、別の観点の 1 回目である。レビュー修正を確かめるのは著者の通読で、reviewer ではない。修正を reviewer に読み
  直させると、読むたびに新しい指摘が生まれて終わらず、限定句と段落分割が積もって本文が
  防御的になる
- **処分記録**: orchestrator は指摘ごとに採用・不採用と理由を 1 行ずつ残し、`quality-gate` へ
  各段に渡した版への report と並べて渡す。受け入れの証跡は「その report + 処分記録 + 著者の
  内容 GO」で、反映後の稿への reviewer verdict は要らない
- **著者の語を動かした直し**: レビューの指摘を採って、brief の Author's words・台帳①にある語か、著者が稿に自分で書いた文を
  足す・外す・言い換える直しをしたら、処分記録のその行に `〔著者の語〕` と書く。通読に渡すメッセージに、著者が通読する稿での行番号と
  動かした語を 1 件 1 行で並べる（例: `L42 「と思います」を外した（確度 F9）`）。並べるだけで採否は聞かず、稿に印も付けない —
  著者は通読で気になった所だけを言う。この種の直しは通読で戻されやすい（2026-11-28 の稿で 3 件）
- **著者の指摘を積む**: 著者の発言が brief・構成・本文・タイトルのどれかを変えたら、反映と同じターンで
  `drafts/<slug>.corrections.md`（gitignore 下、非公開）に 1 件ずつ足す。1 件は著者の発言をそのままコピーした原文・対象・
  修正前後の抜粋（各 2 行まで）・Trigger（何が起きて指摘したか）・Expect（修正が外れていたと分かる観測）。1 つの発言が
  複数箇所を変えたら原文は 1 回で対象を並べる。ここに積むのは著者の指摘で、reviewer と機械の指摘は上の処分記録が持つ
- **著者の撤回**: 著者が反映を却下・撤回した件は、その件に撤回と書いて残す
- **commit へ写す**: その変更を含む記事の commit 本文に、積んだ件を 1 件 1 ブロック（`指摘:` 原文 / `Trigger:` / `Expect:`）で
  `Context:` / `Decision:` / `Review-when:` の後ろに写す。写す前に project の公開安全規約（writing repo は CLAUDE.md の
  Public-repository safety）を原文にも当て、個人のパス・秘密・第三者の非公開情報を `[略]` にし、何を伏せたかを同じ行に書く。
  修正前後の抜粋は `drafts/` にだけ置く。写し終えた件には `drafts/` 側に commit の SHA を書き足す。雛形は
  [`references/author-corrections.md`](references/author-corrections.md)
- **通読で命題が動いたとき**: 著者の通読で命題が動いたら、記事を書き直し（背骨 4: 継ぎ足さずに書き直すかを著者に聞く）、
  brief は記録として後から合わせる。reviewer は走らせ直さない — 書き直した稿を確かめるのは著者の次の通読
- **報告の扱い**: 観点別レビューの「記録だけするもの」（著者の発言が無い一人称の判断など）は、処分記録に残すだけで著者に回さない。
  構造再設計の提案も、著者に別立てで聞かず、orchestrator が採るか捨てるかを決めて処分記録に書く。著者は通読で気になった所だけを言う
- **処分の偏りを見張る**: 処分は書き手の orchestrator が持つ（受け入れを著者の通読が持つので、書き手の文脈での判断が許される。
  eval-foundations「判定者の文脈」）。書き手は自分の稿への指摘を落とす側に偏るので、内容 GO の時点で、著者の通読の指摘のうち
  レビューが先に挙げていたのに orchestrator が不採用・部分採用にした件を数え、`evals/read-through-log.md` に書く。
  この件数が 2 本続けて 1 以上なら、事実・帰属・カテゴリのすり替えの指摘を orchestrator が落とせないようにするか、
  処分を別の agent に移すかを著者に聞く
- **`fact-checker` の回数**: 著者の通読の前に 1 回。以後は、本文に新しい引用・数値・外部ソースが
  入ったときだけ、その差分を対象に回す。全文の再照合は構造が動くたびに同じ主張を払い直すことになる
- **cross-model 指摘の採用**: 初見の読みの findings と、カテゴリのすり替え・事実誤り・帰属の誤りを
  採用候補にし、ヘッジや限定句の追加を求める指摘は採用しない。全採用は一文ずつ正しくして通読を重くする。
  「評価や主張が強すぎる」という指摘は別の型で、観点別レビューから来たものも含めて採用を検討する。直し方は限定句を足すことでなく、
  評価の語を著者の発言の強さへ戻すか、主張の元の事実を確かめること（通読の確度の指摘は 3 稿続けて言いすぎの側だった。`evals/read-through-log.md`）。
  既定の裁定:

  | finding の型 | 既定 |
  |---|---|
  | ヘッジ済み思弁への「根拠不足」 | 不採用（発見調は仮説明示つきの思弁を許す） |
  | 評価の語・主張が、著者の発言や根拠より強い | 常に採用検討。限定句で済ませず、語を戻すか事実を確かめる |
  | カテゴリのすり替え（実行↔動機、順番づけ↔確率の近さ 等） | 常に採用検討 |
  | 概念・歴史的接続の過大主張、帰属の誤り | 常に採用検討 |
  | 専門語・学説の説明不足、説明を精密にする直し案（観点別・初見・fact-checker） | 足す前に、その語や話題を外して言えるかを試す。外せないときだけ、著者の理解として短く足す（背骨 7） |
  | 語の読み取り表の「外れ」「手がかりなし」（初見） | 全件処分する。外す → 著者の語か定着名に替える → 初出で何を指すかを 1 句で書く、の順に試す。channel の読者の界隈の定着名は足さない（背骨 2） |
  | 文体規約違反（register 混在・意図外の常体） | 採用（意図的ブレイクと照合の上で） |
  | 構造再設計の提案 | orchestrator が採否を決め、理由を処分記録に書く |

### 5. Title

内容 GO 済みの本文に対して `headline-craft` で候補を広く作り、その初見読みと約束の監査を見て
著者がタイトルを選ぶ。`headline-craft` には本文のほかに、brief の中心命題と Author's words、台帳①（著者の語）、
下の Title Conventions を渡す。候補を落とす条件は Title Conventions の「著者が決めること」に従う。
タイトル選択後に本文の構造を変えたら、内容 GO とタイトル選択を
やり直す。表現修正だけなら再実行しない。

### 6. Acceptance

`quality-gate` が local contract の証跡を集約して PASS を出した後、著者が公開 GO を判断する。
公開操作は contract が指す project-local publishing skill に渡す。

---

## Citation & Sources Workflow（出典をエッセイに入れる）

fact-check で確定した一次資料を、**本文の出典セクションに編入する**のがエッセイ公開前の標準ステップ。

### 所有と分離

- **embedding はこのワークフローが所有する**。`fact-checker` は report-only（記事を編集しない / author-reviewer 分離）のままで、検証済みソースを「出典セクションに落とせる形」で返すだけ。本文への編入は著者 / orchestrator が行う。
- `fact-checker` の出力（verdict が ✅ / ⚠️ のソース URL 群）が canonical input。

### 手順

1. fact-check 通過後、verdict が ✅ ACCURATE / ⚠️ PARTIALLY のソースを集める（❌ / ❓ のソースは載せない）。
2. ブロックの構成規則（テーマ別グループ化・重複 URL 排除・一次資料優先）は **`fact-checker` agent が持つ**（report を出す側が実値を持つ）。ここでは再掲しない。
3. 本文末に出典セクションを作る。
4. 本文で著者自身の既発表（DOI / repo / 論文）に言及していれば、それも出典に含める。

### 媒体別ポリシー

| 媒体 | 出典の置き方 |
|---|---|
| エッセイチャンネル | 末尾に `## 出典・参考文献`（ブロック構成は `fact-checker` の出力に従う） |
| 実用チャンネルの記事 / tutorial | 本文中の inline link を基本に、必要なら末尾に補助的な References |
| 学術 paper | 本ワークフローではなく `citation-formatter` agent（`~/MyAI_Lab/paper-lab` 常駐、`paper-ecosystem` の一部。in-text ↔ reference の 1:1・format・DOI 検証） |

引用ごとに要る検証の深さ（帰属・中身・評価）は [`references/publication-procedures.md`](references/publication-procedures.md) を読む。

### 翻訳記事の出典

`prose-translation` で訳した記事は、原文の出典セクションを引き継ぐ。**URL / DOI は保持**し、description のみ英訳する。

---

## Genre shapes

どの shape も central thesis と spine に従属する。複数論点を統合できるのは、同じ中心命題の線で
上下関係を持つ場合だけである。

| genre | 構成 |
|---|---|
| 実用記事 / チュートリアル | Entry bridge の直後に、読者が何を得るかを言う。主要節ごとにコードか端末出力を置く。締めは著者の判断で終える（背骨 3） |
| エッセイ / オピニオン | 題材の線に合う形で書く。1 節 1 論点、意見を支える実例を置く。下の 4 段構成は型の一つ |
| ニュースレター | 最初の 1 画面を強くする。近況の羅列にせず洞察を混ぜる。節ラベルで走査可能にする |

### エッセイの 4 段構成（Hero's Journey 型）

essay の型の一つ（出典: Kaguura 2026、ADR-0007）。読者を問題へ連れて行き、答えを渡す稿に合う。比べる稿、問いを開いたまま進む稿には
当てはめない:

1. **Calm Story** — Entry bridge の場面で開き、低認知負荷で読者を著者の声に慣れさせる
2. **Plunge（緊張）** — 読者が乗ったところで、大きな問題・不都合な真実・パラドックスを提示する
3. **Solution** — フレームワーク・中核ルールを提示して読者を引き上げる
4. **Higher Ground** — 開始時より高い位置で終える。未解決のまま残すこと自体が Higher Ground になりうる

### Environment-dependent implementation handoff

local path・既存設定・認証・権限に依存する変更を読者へ渡す記事では、人間向け本文だけで問題・判断則・
採用境界を完結させた後に、読者の coding agent へ渡す standalone prompt を置ける。prompt は read-only で
環境を調査して実装 plan を返し、人間の承認前に編集・install・commit・publish しない。

### Voice

register と語尾の実値は channel contract が持つ。contract が無い task では推測しない。AI slop と voice
drift の兆候を見つけたときと、日本語稿を公開前に推敲するときに [`references/style-diagnostics.md`](references/style-diagnostics.md) を読む。
推敲では、同じファイルの「日本語の構文の手当て」の照合を通った案だけを採る。推敲は表現修正なので
内容 GO とタイトル選択はやり直さず、推敲後の稿を著者が通読する。
AI が本文を書いた稿は、全 channel で [`references/publication-procedures.md`](references/publication-procedures.md) の「AI 開示」の型で末尾に開示を書く。

---

## Title Conventions

### 目的

一覧で題を見た読者が、何についての記事かが分かり、著者の問いに引っかかること。

### 守ること

- **誠実さ**: 本文が回収しない約束をしない。数字は本文の実測値・件数だけを使う — 判定は「その数字は記事の中身の証拠か、器の飾りか」
- **検索語**: 記事の対象であるツール名・固有名詞を題に残す
- **channel 制約**: 字数と記法は project の channel contract が正本で、ここには書かない

### 著者の題の形

第一の形は**前提を問う**。著者や読者が当然としている前提を疑う問いを、著者の言葉のまま題に置く。
問いは、読者も自分のこととして持てるものにする。
素材は editorial brief の Author's words と台帳①、本文が引用する著者の発言、本文の節見出し。

形を示す例（著者の既存の題。語を写すためのものではない）:

- Claude Codeに「お前自身がLLMだろ」と言った日
- 自律エージェントにオーケストレーション層は本当に必要か
- 業務の中にいる人は、それを「ドメイン」とは呼ばない

成り立つ条件は、その問いに本文が答えているか、答えられなかったことを本文が正直に書いていること。

### 著者が決めること

誠実さ以外の理由では候補を落とさない。採否は著者が決める。

*この節は**規範**の正本。候補生成と、本文から切り離した初見読み・約束の監査は `headline-craft` が正本。*

---

## How to Extend (Project Overlay)

プラットフォーム固有の値（文字数上限、タグ仕様、組織固有の禁止表現など）は project の
`.claude/rules/<publishing-channels>.md` に置く。contract は背骨と本 skill の手順を再掲しない。

## Related（この flow の外へ route する先）

- `prose-translation` skill — 日英双方向の voice 保持翻訳。一文・一段落の翻訳はこちらだけで足りる
- `social-post` skill — 記事の告知と著者の断片を X / Bluesky / Substack Notes の Buffer 下書きにする（Voice は SNS register への意図的分岐）
- `public-comment` skill — 公開 thread への返信
- `readme-writer` skill — README / repo トップページ（Voice は ですます への意図的分岐）
- `llms-txt-writer` skill — AI 向けドキュメント（llms.txt / FAQ 等）
- `headline-craft` skill — 「開かせる一行」の候補生成。規範は本 skill の Title Conventions
