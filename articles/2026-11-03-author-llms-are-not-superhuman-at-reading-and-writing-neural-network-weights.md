---
name: "LLMs are not superhuman at reading and writing neural network weights"
genre: "article"
url: "https://www.seangoedecke.com/llms-are-not-superhuman-at-reading-and-writing-neural-network-weights/"
published: "2026-11-03"
flags: ["unverified"]
risk_notes: "Qwenのループ解消や32k超の数学タスクへの効果は記事内で著者が紹介する結果であり、この記事だけでは独立に検証されていない。記載の分析・調整手順の実用性と再現性も未確認。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ai_hakase_/status/2123764909301248499"]
fetched_at: "2026-12-26T00:16:12.843699+00:00"
---

# LLMs are not superhuman at reading and writing neural network weights

## テーマ

- LLMがニューラルネットワークの重みを直接読み書きした事例を取り上げ、重みの解釈や編集がどの程度新しい能力なのかを論じる技術記事。

## 著者の主張

- 著者は、小規模ネットワークの重みからゲームを推測する例は入力チャンネルの意味や配置を踏まえれば人間にも分析可能で、Qwenの長文ループ問題への重み編集も既存のsteeringやabliterationの考え方に沿うと主張する。記事には、重みをreshape・transposeし、入力チャンネルごとのL2ノルムを計算してヒートマップ化するPythonコードと、ループする文章・しない文章の残差差分に基づいて関連重みを調整する考え方が記載されている。

## 裏取り・注意点

- 記事本文で確認できる具体例は、ゲーム用ネットワークの第1層重みからチャンネル別ノルムを計算するコード。Qwenのループ解消については著者が論文中の結果として紹介している。記事が説明する機能・手順と著者の評価を区別し、結果の独立検証や手順の再現性は未確認として扱う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Sean Goedecke, “LLMs are not superhuman at reading and writing neural network weights”

## 変更履歴

- 2026-12-26: 初回登録
