<!-- origin: shimo4228 -->
# Publishing Channel Contract

このファイルは writing repo の媒体固有の値だけを持つ。著者の方針と執筆の原理は `.claude/rules/writing-principles.md`、
執筆手順は project-local `writing-ecosystem`、タイトルの候補と点検は `headline-craft` が持つ。ここには path、読者との約束、
register、レビューの構成、機械検査、platform 形式、公開 handoff だけを置く。

## Channel routing

| Channel | Path matcher | Reader promise | Register | Reviewers | Deterministic checks | Title constraints | Publish handoff |
|---|---|---|---|---|---|---|---|
| Zenn | `articles/*.md` | 検索・feedから来たengineerが、数秒で用途を理解し再現または判断できる | 日本語ですます。直接指示・具体観察・判断則を優先し、修辞疑問で結論を弱めない。結論の決め台詞を常体で置くのは著者の意図的ブレイクとして許容し、reviewerはCRITICALにしない | 観点別 5 本 | `npm run validate`; `npm run evidence -- articles/<slug>.md`（deviations 0。公開直前は`--online`も）; brief の Figure plan が本文と一致（人手） | 原則50字以内、正確さに必要なら60字まで。em dash（——）連結不可 | `zenn-format` → `publish-article` |
| Dev.to | `articles-en/*.md` | 英語圏のengineerが同じ成果を再現または判断できる | Natural English。direct、practical、outcome-first。essayistic hedgeへ寄せない | EN 訳は 2 本（Shared acceptance profile） | `devto-translator` self-check; `devto_crosspost.py post <slug> --dry-run` | local上限なし。検索/フィードは原稿の性質で選ぶ | `devto-translator` → `publish-article` |
| note | `note/*.md` | 読者が、一つの問いを自分の問題として考えられる | 日本語ですます、発見調。評価は問いへ開けるが事実は断定する | 観点別 5 本 | 新規稿はfrontmatterなし; brief の Figure plan が本文と一致（人手） | platform上限なし。feedで問いと対象が分かる。feedのカードで見えるのはPCで約33字・モバイルで約30字（2026-10-01 著者観測）なので、対象語と問いは先頭30字に置く | `note-publishing` |
| Substack | `substack/*.md` | 英語圏の一般読者がJA正本と同じ問いを追える | Natural English、discovery tone。JA正本の確度を保つ | EN 訳は 2 本（Shared acceptance profile） | 新規稿はfrontmatterなし; `prose-translation`後のレビュー完了; 図は英語版でJA稿と同じ位置 | title/subtitleを分ける | `substack-publishing` |

Qiita は行を持たない。Advent Calendar のように著者が指示したときだけ、Zenn 稿と同じ本文を載せる。本文の決まりは Zenn 行を当て、Qiita 用の本文（frontmatter なし、画像は外部 URL）は `drafts/<slug>/` に置き、公開と編集は著者のログインしたブラウザで行う（2026-12-20 と 12-24 の unwritten-textbook-morning-lectures が例）。

Reader promise は媒体の外枠で、1 本ごとの読者と、その人にどう変わってほしいかは brief の Reader と Change が決める。

path がどの行にも一致しない、または複数行に一致する場合、`writing-ecosystem` と
`quality-gate` は推測せず BLOCKED を返す。

## Shared acceptance profile

全channelで次の証跡を要求する。レビューの回数と、反映後の稿を確かめる役は `writing-ecosystem` の指摘の処分規律が持つ。

JP 正本がこの profile を通った後の EN 訳（Dev.to / Substack）は、`review-prose` と `review-conventions` の report とその処分記録、AI 開示、
public-safety、channel の機械検査、著者の公開 GO で受け入れる。中身は JP で検証済みなので、初見の読み・
`fact-checker`・`headline-craft` は EN では回さない。EN の題は translator の推奨案で決める。

- 処分記録: orchestratorが指摘ごとに採用・不採用と理由を1行ずつ残している
- 観点別レビュー: 初稿への report が 3 本（`review-structure` / `review-certainty` / `review-explanation`）、2 段目に渡した版への
  report が 2 本（`review-prose` / `review-conventions`）あり。CRITICAL と Pending / unverified は全件処分済み。「記録だけするもの」は処分記録に残っている
- 初見の読み（Codex plugin の `codex:codex-rescue`、読み取り専用、文面は `writing-ecosystem/references/first-contact-read.md`）: 初稿への
  reportあり、または処分記録に「別系統の読み: なし（理由）」。FAILの根拠になったfindingと、カテゴリのすり替え・事実誤り・帰属の誤り、
  語の読み取り表の「外れ」と「手がかりなし」は全件処分済み
- 引き算の読み（JP 稿のみ。Claude 1 本、読み取り専用、文面は `writing-ecosystem/references/subtraction-read.md`）: 1 段目の処分を反映した版への
  report があり、候補は全件処分済み（削った文と移した文は処分記録に全文）。または処分記録に「引き算の読み: orchestrator が代行（理由）」
- 語の自然さの読み（JP 稿のみ。Codex と Claude の 2 本、読み取り専用、文面は `writing-ecosystem/references/word-naturalness-read.md`）: 2 段目に渡した版への
  report が 2 本あり（片方が使えないときは処分記録に「語の自然さの読み（<モデル>）: なし（理由）」）。両方の候補は全件処分済み
- `fact-checker`: INACCURATEとPARTIALLYは全件処分済み（訂正、または一次ソースで反証）
- 著者の内容GO: レビュー反映後の本文に対して出ている
- タイトル: 著者の内容GO後（= 本文の最後の構造変更後）に `headline-craft` を実行し、その候補から著者がタイトルを選択済み
- AI 開示: AI が本文を書いた稿は、全媒体で`writing-ecosystem/references/publication-procedures.md` の開示 block を
  最末尾に収録済み。Zenn も対象（AI 利用が前提の読者にも、この稿で誰が何をしたかは情報になる）
- source embedding: Zenn/Dev.toは検証済み主張をinline linkまたはReferencesへ、note/Substackは
  検証済みsourceを末尾へ、orchestratorが編入済み。確かめるのは機械検査と著者の通読
- public-safety: 秘密は commit 時の secret scan が止める。個人pathは Zenn 稿で `npm run evidence`、ほかの channel では
  orchestrator がホームディレクトリの絶対pathを grep して 0 件を確かめる。未sanitized screenshot / raw log は著者の通読が見る

`quality-gate` はこのprofileと上表の機械検査を集約する。reviewerを起動したり、文章を再判定
したりしない。

## Zenn frontmatter

fieldと記法は `zenn-format` が正本。公開と予約の値だけをここに置く。

- `published_at` は `YYYY-MM-DD HH:MM`（JST）。`published: true` の稿は即時公開でも必須（無いと `npm run generate:index` が止まる）
- 予約登録自体が投稿上限に計上される。予約するときは公開予定日の3日以上前にpushし、Zennのデプロイ履歴を確認する
- 登録拒否後は上限解除後のpushでdeployを再triggerする

## Practical-channel evidence

Zenn / Dev.toの技術記事では、意思決定のwhyとtrade-offを説明する。中心命題を進めるcode / terminal
evidenceだけを使い、snippetは実行・検証済みにする。code blockはlanguageを指定し、読者の理解に
必要ならsource pathを示す。著者環境のpath、skill名、設定は本文内で説明し、内部文脈の代わりにしない。

## Material locations

- evidence dossier: `drafts/article-context_<slug>_<date>.md`（collect-context の既定名。`drafts/` は git 管理外）。末尾の
  `## インタビュー` 節がインタビューと議論の台帳
- editorial brief: `docs/plans/<slug>.md` — 公開（git に載る。公開可能な書き方で書く）
- レビューに渡した版・著者の指摘: `drafts/<slug>/review.md`（1 段目。旧稿は `frozen.md`）と `drafts/<slug>/review-2.md`（2 段目）、`drafts/<slug>.corrections.md` — 非公開（`drafts/` は gitignore）
- 認証・画面ログ・投稿台帳: `.notes/` — 非公開（gitignore）

## Related links

Zenn / Dev.toの全稿は、末尾の関連link節に次の2行を含める。節が無い稿には`## 関連リンク`
（EN: `## Related links`）を末尾に新設する。Dev.to既公開分はplatformにupdate手段が無いため
遡及しない。

```
- [この記事のMarkdown正本（GitHub）](https://github.com/shimo4228/writing/blob/main/articles/<slug>.md) — 全記事のMarkdownと索引（docs/PUBLICATIONS.md）は同じリポジトリにあります
- [著者のGitHub](https://github.com/shimo4228) — DOI 付きの研究リポジトリ一覧
```

2行は行き先が違うので併記する。正本リンクは**書いたもの**のコーパスへ、著者hubは**作ったもの**（DOI付きの研究repo群）へ届く。
Zennの記事ページはhubへのリンクを持たないので、本文末の1行が唯一の導線になる（経緯: `docs/decision-history/0012-zenn-review-deterministic-layer.md` Decision 7）。

本文中のself-linkは読者の実行導線または直前の主張を支える一次資料に限定し、それ以外は末尾へ置く。

## 表記

この repo の稿で決めた表記。reviewer と翻訳はこの表に従う。「」で引く発言、コード、固有名は対象にしない。
`review-prose` が稿の中の表記ゆれを挙げ、orchestrator がどちらかに決めたら、その処分と同じターンでここに 1 行足す。
著者が通読で表記を直したときも足す。

| 使う | 使わない | 範囲 |
|---|---|---|
| ない | 無い | 地の文 |
| いま | 今 | 地の文 |
| 段階 | 段 | 段階の意味で使うとき |
| 解釈 | 読み | 解釈の意味で使うとき |
| 手段 | 手 | 手段の意味で使うとき |
| 続ける | つづける | 地の文（「働き続ける」のような補助動詞を含む） |
| 普段 | ふだん | 地の文 |
| 入口 | 入り口 | 地の文 |

## Cadence and scheduling

- Zenn: 新しい記事は、著者が指示した稿（例: 2026-12-20 の unwritten-textbook-morning-lectures）のほかは投稿しない（2026-11-21 著者判断）。既公開の記事の修正は扱う
- note: 原文転載は著者が一括承認した分を1日最大1本。無人配信（09:00 JST）は未有効化で、現行の運用は `docs/note-pipeline.md`
- Dev.to: 続ける（2026-11-21 著者判断）。著者の公開GO後に英訳ができ次第すぐ投稿するのを既定とする
- `scripts/schedule.json` schemaは `.claude/refs/schedule-schema.md`

## Dev.to contract

- `description:`をfrontmatterに含める
- parserは`topics:` YAML listと`tags:` comma-separated stringを読む
- cover: `images/covers/{slug}.png`をGitHub raw URLで参照

## note / Substack contract

- note初出のJA正本は`note/<slug>.md`。Zennからの原文転載は`articles/<slug>.md`が正本で、`note/<slug>.md`は転載版。ENは`prose-translation`で`substack/<slug>-en.md`へ訳す
- 新規稿はfrontmatterなし。既存の旧mirrorは変更しない
- 図の決まり・手順・置き場は `writing-ecosystem/references/essay-figures.md`
- 公開後は`scripts/corpus.yml`を更新し、`npm run generate:index`

### 段落（note / Substack、2026-11-21 著者判断）

読者の多くはスマホで読む。段落の切れ目を、話が変わる所の合図にする。

- 話が変わる所で段落を分ける。目安は 1 段落 4 文・150 字程度まで（スマホでおよそ 5〜6 行）。これを超える段落は、
  中の話の変わり目を探して分ける。結論や転換を言う 1 文は、それだけで 1 段落にしてよい
- 段落の中では改行しない（Markdown の行末 `\` や半角スペース 2 つ、note の Shift+Enter を使わない）。1 文ごとに改行すると、
  文の終わりと話の変わり目が同じ見た目になり、段落の切れ目が合図にならない
- 段落は、その段落が何の話かを言う語で書き出す（流し読みの目は段落の書き出しに集まる。NN/g の F 字型の読みの研究 https://www.nngroup.com/articles/f-shaped-pattern-reading-web-content/ ）
- EN 訳は JA の段落の切れ目をそのまま保つ

4 文・150 字は経験則の目安で、読みにくいという指摘が出たら値を直す。
