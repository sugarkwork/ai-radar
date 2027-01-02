---
name: "ProxyCam: Extreme-View Video Reshooting with Proxy Representation"
genre: "article"
url: "https://arxiv.org/abs/2612.00794"
published: "2026-12-01"
flags: []
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2129962387746717697"]
fetched_at: "2027-01-02T09:57:37.719540+00:00"
---

# ProxyCam: Extreme-View Video Reshooting with Proxy Representation

## テーマ

- 大きく視点を変える動画リショットで、詳細な3D再構築の代わりに粗いアニメーション付き3Dプロキシを構造・動きの手掛かりとして使う手法。

## 著者の主張

- 著者らは、ソース動画から基本的な3Dプリミティブと軌跡で構成したプロキシを作り、元カメラと目標カメラの軌跡からそれぞれ描画したプロキシ映像を生成モデルに与える方法を提案している。論文記載の実装では、事前学習済み動画モデルMiniMax H3をLoRAで適応し、ソース動画を外観・動きの参照、両プロキシ映像を幾何学的ガイダンスとして使用。プロキシの補完・編集により、元映像で見えなかった領域の内容を誘導できると著者らは報告している。

## 裏取り・注意点

- 論文本文に手法、学習設定および評価方法の記載がある。カメラ制御や生成品質の優位性、未観測領域の生成に関する効果は著者らの実験報告であり、独立した再現確認ではない。arXiv本文ではコードとデータセットはプロジェクトページで後日公開予定とされている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文本文: https://arxiv.org/html/2612.00794

## 変更履歴

- 2027-01-02: 初回登録
