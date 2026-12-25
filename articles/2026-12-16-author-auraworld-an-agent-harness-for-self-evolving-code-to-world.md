---
name: "AuraWorld: An Agent Harness for Self-Evolving Code to World"
genre: "3d-motion"
url: "https://arxiv.org/abs/2612.26709"
published: "2026-12-16"
flags: []
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/rS_alonewolf/status/2133570914096718326"]
fetched_at: "2026-12-25T02:45:26.807916+00:00"
---

# AuraWorld: An Agent Harness for Self-Evolving Code to World

## テーマ

- コードで定義した3D世界と動画拡散モデルを組み合わせる研究。エージェントが参照画像から実行可能な世界を構築し、操作を表す簡易動画を生成する。生成映像をレビューして条件を修正し、採用した簡易動画と生成映像のペアで世界専用LoRAを学習する。弱点に応じて次の課題を計画し、反復する。

## 著者の主張

- 著者らはMiniMax-H3を基盤に評価し、2回の反復後、事前学習済みH3に比べ操作忠実度が14.65ポイント向上したと報告。対話型動画世界モデルとの比較ではLingBot-World 2.0より総合スコアが10.69ポイント高かったとしている。

## 裏取り・注意点

- 原論文の手法、実験設定、評価表を確認。数値は著者による評価結果で、LLM評価器を使用している。改善値はそれぞれ比較対象と指標が異なる。実用的なゲームエンジンの完成や個人環境での動作を保証する結果ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [arXiv論文・公開履歴](https://arxiv.org/abs/2612.26709)（2026-12-16）。[論文HTML全文](https://arxiv.org/html/2612.26709v1)のMethod、Experiments、Ablation Studyを参照。

## 変更履歴

- 2026-12-25: 初回登録
