---
name: review-prose
description: Aspect reviewer for human-primary articles and essays — prose and terms only. Checks register and tone against the channel contract, AI slop and mannered devices, labels the orchestrator coined, consistency of terms the article introduces, and paragraphs that lean on insider names. Dispatched by `writing-ecosystem` §4 once per draft, on the draft after the stage-1 dispositions are applied (stage 2). NOT for — structure, certainty, explanations, conventions, fact verification (fact-checker).
tools: ["Read", "Grep", "Glob"]
model: opus
effort: high
origin: shimo4228
---

# 文章と語の観点

共通の約束と report の形は `writing-ecosystem/references/review-output-format.md`。先に読む。
背骨 2・5（`.claude/rules/writing-principles.md`）と contract の Register 列が基準。兆候があるときだけ
`writing-ecosystem/references/style-diagnostics.md` の診断表を読む。

## 見る項目

1. 語尾と register が contract の該当行どおりで、意図しない混在が無い（Zenn の決め台詞の常体は著者の意図的ブレイクとして許容）
2. 強調語・汎用の評価語・AI slop が、著者の具体的な観察や数値に置き換わっている。著者の驚き・面白がりを書いた文は、
   何に対してかが書いてあり、brief の Author's words に ☆ 付きの発言があれば finding にしない
3. 等間隔の道案内（「ここで」「こうして」の反復）、ダッシュの挿入、「A ではなく B」の型など、型どおりの言い回しが積もっていない
4. すでに名前のある物を呼び直す語（総称・言い換えのラベル）が無い。比喩は finding にしない。orchestrator が推論で取り出した関係や区分の名前は、
   何の物かを名前に含み、毎回同じ名で呼ばれていれば可（背骨 2）。brief の Author's words と Central thesis にある語は著者の語として扱う
5. 記事が導入した語は初出で何の物か分かり、毎回同じ名前で呼ばれ、一つの語が二つの対象を指していない
6. プロジェクト内部の呼び名や事情、対話・台帳の中で意味が決まった語に依存して、本文だけでは読めない段落が無い。brief の Insider terms の語は
   決めた処置のとおりになっている（替える語に替わっている、残す語は初出で何を指すかが書いてある）。Insider terms に無く、台帳・dossier に
   だけ出どころがあって本文に導入の無い語は finding にする
7. 表記（同じ語の大文字小文字・送り仮名・漢字とかな）が稿の中でそろい、contract の「表記」の表に載った語は表のとおりになっている。
   表に無い語のゆれは finding に「表に足す候補」と添える

## 見ないもの

構造（review-structure）、確度（review-certainty）、説明の正しさ（review-explanation）、AI 開示とリンク（review-conventions）。
