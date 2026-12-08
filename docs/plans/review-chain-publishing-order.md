# Plan: レビューの並びを出版の工程と照らして直す

2026-12-08。状態: 著者が承認（決定 6 件を一問ずつ選び、「じゃお願い」）。

## 目的

執筆のレビューを出版の工程（企画 → 構成編集 → 文章編集 → 校閲 → 校正 → 専門チェック、工程をまたぐ表記統一表）と
照らして点検し、見つかった 5 点を、役を足さずに並べ替え・削除・書き直しで直す。

## 点検で見つかったこと

- 粒度の順になっていない。構造・確度・説明・文章・規約・事実・初見の読みが同じ初稿に並列で当たる。2026-11-28 の稿
  （`meditate-only-when-unhappy`）では、構造の指摘で削った段落に確度と説明の指摘も出ていた。表記の統一（`review-prose` 項目 7）は
  書き直し前の版を見るので、反映で入った文には当たらない
- 初見の読みの checklist が 8 観点を 1 つの文脈で見ていて、語と呼び名・命題の一貫・各節の役割が観点別レビューと重なる。
  本文内の矛盾は `review-explanation` 項目 2、`review-certainty` 項目 5 の後半、初見の読みの 3 者が見ている
- report の区分が重大度だけで、採否は orchestrator が決め、著者に見えるのは反映後の稿だけ。`evals/read-through-log.md` では
  処分が両方向に外れている（落として通読で指摘された件が 11/14・11/21・11/23 に各 1、レビューに従って直して通読で戻された件が
  11/28 に 3）。戻された 3 件はどれも著者の語か内容に触れる直しだった
- 記事をまたいで持ち越す表（contract の Project terminology）は 7 語とも旧プロジェクトの語で、検査は Zenn 稿だけ。稿ごとに決めた
  表記（11/28 の「無い → ない」「今 → いま」）は非公開の処分記録にしか残らない
- 「書かない」を記録する場所が無い。brief の Spine を著者に確かめる決まりは 11/28 の稿で取られていない

## 変更

著者が選んだもの。

1. **レビューを 2 段にする。** 初稿に `review-structure`・`review-certainty`・`review-explanation`・`fact-checker`・初見の読み。
   その処分を反映した、通読に渡す版に `review-prose`・`review-conventions`・語の自然さの読み。本数と各 1 回の決まりは変えない
   （`writing-ecosystem/SKILL.md` §4 と処分規律、`publishing-channels.md` の Shared acceptance profile、agent 2 本の description）
2. **初見の読みの checklist を削る。** 残すのは brief を持たない読み手にしか見えない項目（第一画面、内部文脈への依存、遠い後方参照、
   時間の流れ、編集のメタ発言、訳文の直訳調）と、文面が頼む矛盾・すり替え・帰属。Terminology、Title and central-thesis
   carry-through、One-sentence test を外す（`agents/prose-clarity-reviewer.md`）
3. **レビューに従って著者の語を動かした箇所を、通読の受け渡しに添える。** 稿に印は付けず、判断も仰がない。行番号と動かした語を
   数行で並べる（`writing-ecosystem/SKILL.md` の処分規律）
4. **用語の表を表記表に入れ替える。** 旧 7 語を外し、過去の処分記録にある表記の決定で置き換える。表記を決めるたびに
   orchestrator が 1 行足す。表の中身は著者が見てから入れる（`publishing-channels.md`、`scripts/zenn_evidence.py` の `TERMINOLOGY`、
   `agents/review-prose.md`）。この項目は別 commit にする
5. **企画の役は足さない。** 台帳⑥に「書かない」の行を足す。Spine の確認は、著者が稿をレビューに回すと言えば通読で受けることにし、
   そのことを処分記録の冒頭に書く（`article-interview/references/ledger.md`、`writing-ecosystem/SKILL.md` §2b・§2d）
6. **public-safety scan の行を、誰が何を見るかに書き直す。** 機械検査は note に広げない（`publishing-channels.md`）

orchestrator が決めたもの（答えが一つに決まり、git で戻せる）。

- 本文内の矛盾の担当を `review-explanation` 項目 2 に寄せ、`review-certainty` 項目 5 の後半を外す
- `prose-clarity-reviewer.md` の description を §4 に合わせる（Codex が使えないときは Claude で代替しない。構造凍結の語を外す）

## 変えないもの

- 企画の関門を AI に持たせない設計、反映後の稿を reviewer に読み直させない決まり、処分を orchestrator が持つこと
- ADR-0013 の失効条件 1 は、通読ログの 11/21・11/23・11/28 が先取り 0 で文面上は当たるが、2 本は Codex のモデルが未確認。
  著者は checklist を削って残すと決めた

## 確かめること

次の 2 本の `drafts/<slug>.corrections.md` と `evals/read-through-log.md` で見る。

- 通読の指摘のうち、表記と語の指摘が減るか（2 段目が反映後の版に当たる効果）
- 受け渡しに添えた箇所のうち、著者が戻した件数（0 が 2 本続いたら、添えるのをやめるかを著者に聞く）

## 実行者の決定

この session で実装する。変更は skill・rule・agent 定義の散文で、文脈は点検の会話にある。項目 4 のスクリプトの変更（定数の
入れ替えとテストの追従）も数行なので同じ session で行う。
