# note ハッシュタグの測り方と自記事のタグ

`note-publishing` の「ハッシュタグ」節が使う。タグの記事数・転送先・コンテストはすぐ古くなるので書き残さず、記事ごとに下の
取得方法で測る。「自記事のタグ」表は、note を公開するたびに取得方法 4 で取って行を足す。

## 取得方法

認証は要らない。間隔は 1.5 秒以上空ける。429 が返ったら、それ以上取らずに止めて著者へ報告する（rate limit は policy signal として扱う）。

```sh
TAG=ClaudeCode   # 日本語のタグは URL エンコードする（例: python3 -c "import urllib.parse,sys;print(urllib.parse.quote(sys.argv[1]))" 自動化したいこと）
D=.notes/note-publishing/hashtags; mkdir -p $D   # 応答はファイルに落としてから読む（curl を interpreter へ pipe すると PreToolUse hook が止める）

# 1. 転送先を見る。/tag/ ならキーワードページ、/contest/ ならコンテスト、404 ならまだ無いタグ
curl -s -o /dev/null -w '%{http_code} %{redirect_url}\n' "https://note.com/hashtag/$TAG"

# 2. 記事数・関連タグ・開催中のコンテスト
sleep 2; curl -s "https://note.com/api/v2/hashtags/$TAG" -o $D/v2.json
python3 -c "import json;d=json.load(open('$D/v2.json'))['data'];print(d['count'],[h['name'] for h in d['relatedHashtags']],[(c.get('name'),c.get('openAt'),c.get('closeAt')) for c in d['relatedContests']])"

# 3. 新着 50 件の時間幅（新着欄に記事が残る時間の目安）
sleep 2; curl -s "https://note.com/api/v3/hashtags/$TAG/notes?order=new&page=1" -o $D/new.json
python3 -c "import json;from datetime import datetime as T;n=json.load(open('$D/new.json'))['data']['notes'];t=[T.fromisoformat(x['publish_at']) for x in n];print(len(n),'件',round((max(t)-min(t)).total_seconds()/60),'分')"

# 4. 自記事に付いたタグ（NOTE_ID は公開 URL の n で始まる id）
sleep 2; curl -s "https://note.com/api/v3/notes/$NOTE_ID" -o $D/note.json
python3 -c "import json;d=json.load(open('$D/note.json'))['data'];print(d['publish_at'][:10],' '.join(h['hashtag']['name'] for h in d['hashtag_notes']))"
```

`/hashtag/<tag>` が 307 を返すと、レスポンス本文にも転送先が埋め込まれる。キーの位置は、v2 が `data.count`・`data.relatedHashtags`・`data.relatedContests`、v3 が `data.notes[].publish_at`・`like_count` と `data.count`。

## 自記事のタグ（note API v3 `hashtag_notes`）

| slug | 公開 | tags |
|---|---|---|
| after-become-somebody-went-away | 2026-12-27 | #瞑想 #何者かになりたい #渇愛 #自由エネルギー原理 |
| memento-agent-memory | 2026-12-19 | #エージェントメモリ #CLAUDEmd #ClaudeDuet #メメント #クリストファーノーラン |
| meditate-only-when-unhappy | 2026-11-28 | #瞑想 #仏教 #煩悩 #自由エネルギー原理 #仏教モダニズム |
| convention-math-honest-cognition | 2026-11-23 | #瞑想 #仏教 #執着 #確率 #天気予報 #情報理論 #自由エネルギー原理 |
| thinking-romanticism | 2026-11-21 | #瞑想 #上達 #暗黙知 #ポランニー #熟達 |
| sectarian-dispute-failure-of-buddhism | 2026-11-15 | #哲学 #仏教 #宗教 #法華経 #仏教哲学 |
| human-eval-final-artifact | 2026-11-14 | #AI #評価 #LLM #説明責任 #eval |
| stopped-music-ran-out-of-asks | 2026-11-09 | #AIコーディング #AIと音楽 #剥奪 #作る意味 #音楽をやめた |
| impression-full-swing | 2026-11-03 | #SNS #瞑想 #X #承認欲求 #インプレッション |
| nirodha-samapatti-reemergence | 2026-10-18 | #経験 #AIエージェント #意識 #瞑想 #計算論的現象学 |
| harness-scope-writing-harness | 2026-10-04 | #Claude #スキル #AIライティング #MOD #ハーネス #自動化したいこと #ClaudeMods |
| agi-judgment-trail | 2026-10-01 | #ClaudeCode #情熱 #AGI #不条理 #無意味 #ハーネスエンジニアリング |
| lost-referents-in-generated-prose | 2026-09-28 | #AI #ClaudeCode #AIライティング #ハーネス #AIスロップ #共通基盤 |
| agent-blackbox-capitalism-timescale | 2026-09-18 | #エージェント #AI倫理 #ブラックボックス #Scaffolding |
| agent-causal-traceability-org-adoption | 2026-09-17 | #AI #エージェント #事故 #自律エージェント #AIアカウンタビリティ |
| ai-agent-accountability-wall | 2026-09-15 | #責任 #エージェント #AIガバナンス #看板 #AIアカウンタビリティ |
| domain-knowledge-travelers-vocabulary | 2026-09-13 | #AI #キャリア #働き方 #AIエージェント #ドメイン知識 |
| ai-externalized-accountability-pollution | 2026-08-06 | （なし） |

似た語が別のタグとして並んでいる。#ハーネス と #ハーネスエンジニアリング、#エージェント と #AIエージェント。表記をそろえるかは著者が決める。

この表は、タグとインプレッションの関係を示さない。記事ごとの観測期間（公開から 0〜59 日）がそろっていないうえ、API はインプレッションの流入元を返さない。

## 公式と食い違う観測

ヘルプの上限は 10 個だが、他人の公開記事に 12 個（n6193cc3277b9）と 16 個（nfd66b7efdc42）のタグが付いていた。上限より前に付けたタグか、アプリ経由かなど、理由は確かめていない。提案は 10 個以内に収める。

## 二次資料（報告、未確認）

- 推奨個数は、実践者によって 3 個から 10 個まで割れている。2025〜2026 年の実践者記事に、個数やタグの有無を変えて PV を比べた定量検証は見つからなかった（2026-10-04 調査）
- 2026-09-08 の新しいダッシュボードのインプレッションには、ハッシュタグページでの表示も数えられているという報告がある（design-works.jp、2026-09-19）。ダッシュボードで流入元の内訳が見られるかは未確認
