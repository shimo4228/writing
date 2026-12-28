---
name: article-stocktake
description: 公開済みZenn/Dev.to/note記事の実測メトリクスを収集し、前回の収集との差分を事実としてproject-localに報告する。Use when — 著者が公開後の受信状況を確認したいとき。NOT for — テーマ候補の生成・順位付け、本文改稿、媒体共通の執筆フロー。
user-invocable: true
origin: shimo4228
---

# Article Stocktake Skill

**Purpose:** 公開後に観測した読者の行動（いいね・reactions・views・フォロー）を収集し、前回との差分を事実として報告する。予測も、内容の評価もしない。

---

## Usage

```
/article-stocktake   # 収集 → 前回との差分を報告 → 止まる
```

定期実行はしない。著者が受信状況を見たいときに回す。

---

## Process

### Step 1: 収集（code）

```bash
cd scripts && uv run python metrics_snapshot.py
```

`scripts/metrics/snapshots.jsonl` に追記される（Zenn: liked/bookmarked/comments、Dev.to: reactions/comments/views、フォロワー総数）。API 欠損は fail-soft — 片系が死んでいても続行し、警告のみ。

続けて、Claude アプリの組み込みブラウザ（`mcp__Claude_Browser__*`）でダッシュボードを読み、同じファイルへ追記する。閲覧数は公開 API に無く、ここでしか取れない。組み込みブラウザのログインは切れることがあり、切れているとダッシュボードはログイン画面へ飛ぶ（2026-11-02 時点で 3 週続けて観測）。最初に両ダッシュボードを開いてログイン状態を確かめ、飛ばされた source は下のログイン行に従う。

| source | 画面 | 読む値 |
|---|---|---|
| `zenn_dash` | `https://zenn.dev/dashboard/stats` の「投稿ごとの合計表示回数」（「もっと読み込む」を尽きるまで押す） | 記事ごとの `views`（累計）と、「表示回数」の直近 1 か月合計 |
| `note_dash` | `https://note.com/dashboard` の記事表。期間を「全期間」に切り替えてから読む（既定は過去 28 日間で、記事表もその期間に従う） | 記事ごとの `impressions` / `pv` / `likes` / `comments`（全期間の累計）と、account 行 2 本 — 過去 28 日合計と全期間合計。記事ごとの値の合計が全期間合計と一致するか確かめる |

- 行の形（1 記事 1 行、同じ収集回は同じ `ts`）:
  - `{"ts", "source": "zenn_dash", "slug", "views", "published_at"}`
  - `{"ts", "source": "note_dash", "slug", "note_url", "status", "impressions", "pv", "likes", "comments", "published_at"}`
  - アカウント合計は `"type": "account"` と `"window"` を付けた 1 行
- `slug` は repo の slug。Zenn は表のリンク `zenn.dev/link/articles/<slug>`、note は `scripts/corpus.yml` の URL またはタイトル一致で引く。引けない行は `slug` を空にして `title` を残す
- 数字はスクリーンショットから読まず、javascript_tool で DOM から取る。Zenn は `a[href*="/link/articles/"]`、note は記事表の `tr` のうち `a[href*="/n/n"]` を含む行ごとに、セルの innerText を取り出して数値化し、件数が画面の記事数と一致するか確かめる（note のアカウントは `shimo4228` と `sakamaki4228` の 2 つで、ダッシュボードはログイン中の 1 つだけを出す。どちらを読んだかは `note_url` で分かり、account 行には `"note_account"` を付ける。2026-11-23 に `sakamaki4228` を初めて収集）。行の範囲は公開日（Zenn は「YYYY年M月D日に公開」）を目印に親要素をたどる — 題に「回」を含む記事があり、「回」を目印にすると数値の手前で止まる
- `-` 表示は 0 として記録する
- 組み込みブラウザでは、裏のタブ（`visibilityState: hidden`）でも note の記事表が読み込まれる（2026-10-05 確認）。Chrome の裏タブでは止まった
- ダッシュボードがログイン画面へ飛んだら、Claude in Chrome（`mcp__claude-in-chrome__*`）で同じ画面を読む。Chrome でも未ログインなら、その source を飛ばして報告する（ログインは著者が行う。Zenn の Google ログインは組み込みブラウザでパスキーが使えないので、Chrome 側か別の確認方法を選ぶ）

### Step 2: 前回との差分を報告して止まる

source ごとに最新 ts のレコードを読み、同じ source の前回の収集回と差し引く（収集回ごとに source の組が違うので、全体の最新 ts だけを
読まない）。記事ごとの累計と増分、公開後日数、前回の収集日を並べて著者に見せ、止まる。読むときの材料:

- **届いたか / 刺さったかの分解**: Zenn は `liked / views`（読まれた中での反応）、note は `pv / impressions`（一覧で見えた中で開かれた割合）と `likes / pv`
- note 転載記事は Zenn 版と並べて媒体差を見る

---

## Guardrails（Content Integrity）

- 記事に点・順位・tier を付けない
- 既存記事のエンゲージメント目的のリライトを提案しない。テーマの候補や推薦も作らず、`session-theme-mining` を自動起動しない

---

## Related

- `scripts/metrics_snapshot.py` — raw値の収集
- `scripts/metrics/snapshots.jsonl` — project-local observation record
