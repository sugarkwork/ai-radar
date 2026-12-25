---
name: "MurdokuBench: Interactive Multimodal Reasoning with Verifiable Solutions"
genre: "eval"
url: "https://arxiv.org/abs/2612.41301"
published: "2026-12-24"
flags: []
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/arnaudmercier/status/2136367431782211607"]
fetched_at: "2026-12-25T08:06:24.192534+00:00"
---

# MurdokuBench: Interactive Multimodal Reasoning with Verifiable Solutions

## テーマ

- 同じ論理パズルを文章と間取り画像で提示し、マルチモーダルエージェントの推論を比較する評価ベンチマーク。人物の配置と犯人の両方が正解した場合に成功とする。

## 著者の主張

- 著者によると、1,000問の比較で3モデルの文章条件の正解率は98.1〜98.7%、画像条件は47.3〜71.0%だった。160問に正確な説明を追加すると33〜59ポイント改善した。モデル自身による書き起こしの追加では、報告された95%区間はいずれもゼロを含んだ。

## 裏取り・注意点

- unverified。論文本文で評価設計と報告結果を確認した。盤面の一意解はCP-SATで検査し、classicでは別の深さ優先探索とも照合すると著者は説明する。文章・画像条件には指示文やツールの差もあるため、全差分を画像認識だけに帰属できない。実用性・再現性は独立に検証していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Kefei Yan、Ziyi Yang、Hanlong Liu、arXiv:2612.41301v1。公開日と概要は https://arxiv.org/abs/2612.41301 、評価手順と実験条件は https://arxiv.org/html/2612.41301 。

## 変更履歴

- 2026-12-25: 初回登録
