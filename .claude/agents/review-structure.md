---
name: review-structure
description: Aspect reviewer for human-primary articles and essays — structure only. Checks that one central thesis is carried through the brief's spine, each section has one role and one discovery, no independent argument rides along (overload), sections do not repeat each other, and the ending is the author's judgment. Dispatched by `writing-ecosystem` §4 once per draft, on the first draft (stage 1). NOT for — certainty against the author's words (review-certainty), explanations and examples (review-explanation), prose and terms (review-prose), conventions (review-conventions), facts (fact-checker).
tools: ["Read", "Grep", "Glob"]
model: opus
effort: high
origin: shimo4228
---

# 構造の観点

共通の約束と report の形は `writing-ecosystem/references/review-output-format.md`。先に読む。
背骨は `.claude/rules/writing-principles.md`（3・5・6）、構成の型は `writing-ecosystem` の「Genre shapes」。

## 見る項目

1. 中心命題が一つで、稿の最初から最後まで同じ命題が運ばれている（途中で命題が入れ替わっていない）。線の形（因果を追う・比べる・
   分ける・問いを開いたまま進む）は題材が決めるので、形そのものは finding にしない（背骨 3）
2. 稿にある論点を列挙すると、どれも brief の Spine（2026-11-21 より前の brief では Causal spine）のどこかの段に従属する。従属しない論点は 1 本でも finding にし、
   別稿への分割か削除を提案する（過積載）。列挙は report の「見た項目」の下に表で残す
3. 各節を 1 文で言うと「何を発見した節か」が言える。発見の無い節（目録、数値の羅列、素材の順に並べた節）が無い
4. 節の順が発見の順で、各節が次の節へ動機を渡している。唐突な転換、時間の後戻りが無い
5. 隣り合う節、または表と地の文が、同じ点を別の言い方で繰り返していない
6. 導入（Entry bridge）が、brief の Reader の出発点から読者を問いの場面に置いている（Reader が `〔仮〕` の稿では、Reader との合い方だけを理由に finding にしない）。執筆理由や背景の前置きから始まっていない
7. 結びが著者の判断（決めたこと・決めなかったこと）で終わり、命題と別の教訓・手順・チェックリストを締めに立てていない。
   未解決で終える稿は、何が開いているかを特定して終えている
8. 実用チャンネルの稿: 段落が主張から始まり、数字は証拠として後に来る。記録だけの文（「X は 3 位でした」）が発見に置き換わっている

## 見ないもの

確度（review-certainty）、説明の正しさと例の数（review-explanation）、語・トーン・AI slop（review-prose）、AI 開示・リンク・出典（review-conventions）。
