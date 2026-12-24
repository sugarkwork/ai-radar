---
name: "How we built Claude Code auto mode: a safer way to skip permissions"
genre: "article"
url: "https://www.anthropic.com/research/claude-code-auto-mode"
published: "2026-03-25"
flags: ["unverified"]
risk_notes: "評価値はAnthropicが社内・合成データセットで報告したもので、独立評価ではない。記事は実利用時の残余リスクに注意を促している。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2133885142175261009"]
fetched_at: "2026-12-24T18:34:16.208900+00:00"
---

# How we built Claude Code auto mode: a safer way to skip permissions

## テーマ

- Claude Code auto modeの設計と、権限承認をモデルベースの分類器へ委ねる仕組みを解説するAnthropicの技術記事。

## 著者の主張

- Anthropicは、auto modeが入力側のprompt-injection probeと出力側のtranscript classifierによる二層防御を使うと説明している。記事によれば、分類器はまず高速な二値判定を行い、ブロック候補のみ推論を伴う第二段階で再評価する。評価では実社内トラフィック10,000件、実際の過剰行動52件、合成データ流出試行1,000件を用い、全段階の偽陽性率を0.4%、実際の過剰行動に対する偽陰性率を17%、合成流出試行に対する偽陰性率を5.7%と報告している。これらはAnthropicによる評価結果である。

## 裏取り・注意点

- 記事本文に仕組み、判定階層、設定スロット、評価データと限界が記載されているため、記事自体を技術情報の出典として登録。運用方法や効果は記事中のAnthropicの説明・評価であり、独立した再現確認ではない。著者自身も、auto modeは高リスクな基盤で慎重な人手レビューを置き換えるものではなく、残余リスクがあると述べている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Anthropic, “How we built Claude Code auto mode: a safer way to skip permissions” — https://www.anthropic.com/research/claude-code-auto-mode

## 変更履歴

- 2026-12-24: 初回登録
