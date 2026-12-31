---
name: "Agentic Programming of Articulated Motion for Video Authoring and Editing"
genre: "3d-motion"
url: "https://maxwelljon.es/agentic-motion/"
published: "2026-12-15"
flags: ["unverified"]
risk_notes: "論文・プロジェクトページに記載された手法と評価値であり、独立した再現確認は行っていない。実用時の再現性は未確認。"
type: "article"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/cutetoxicguy/status/2138523047678108148"]
fetched_at: "2026-12-31T19:31:42.192626+00:00"
---

# Agentic Programming of Articulated Motion for Video Authoring and Editing

## テーマ

- シーンと関節のある俳優の動きを実行可能な3Dプログラムで表し、動画生成と後続の動作編集に利用する研究プロジェクト。

## 著者の主張

- 著者らによると、視覚ツールを使うLLMエージェントがシーン形状と俳優の関節動作をプログラム化し、動画モデルはそのレンダーとシーン参照から動画を生成する。後続の指示では同じプログラムを修正する。動作コードの検索ライブラリを例示として利用する。プロジェクトページは、直接動画生成・編集との比較で生成指示への追従率が81.9%から91.5%、編集成功率が21.0%から78.1%になったとするユーザー調査結果を掲載している。これらは著者らが報告する評価値である。

## 裏取り・注意点

- 著者のプロジェクトページと同じ題名の論文要旨を確認。論文の実装付録には、Blender Python APIでシーン・カメラ・関節俳優・動作を記述し、ヘッドレスBlender 4.2で実行・レンダーする構成が記されている。手法と評価は著者らの資料に基づく。独立した実機検証や再現性確認は行っていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 著者プロジェクトページ: https://maxwelljon.es/agentic-motion/
論文要旨・公開日: https://arxiv.org/abs/2612.25288

## 変更履歴

- 2026-12-31: 初回登録
