---
name: "Lord of the Rigs: One Tokenizer to Drive Them All"
genre: "article"
url: "https://valeoai.github.io/lord/"
published: "2026-12-06"
flags: []
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
risk_notes: ""
sources: ["https://x.com/tokufxug/status/2130497803113898403"]
fetched_at: "2026-12-28T19:54:28.023083+00:00"
---

# Lord of the Rigs: One Tokenizer to Drive Them All

## テーマ

- 自動運転向けカメラリグの台数・内部パラメータ・姿勢の違いに対応することを目指すLoRDの技術解説。

## 著者の主張

- 記事では、各カメラ画像を共通の内部パラメータを持つ仮想カメラのビューへ再投影し、共有ViTと学習可能なクエリでビューをトークン化して、ビュー間をmax poolingで集約する手法を説明している。事前学習ではLiDAR由来のBEV教師特徴を用い、カメラ姿勢とLiDAR点群に回転・水平移動を加えるとしている。著者らは、3D物体検出、BEV車両セグメンテーション、軌道計画でカメラリグ間の汎化改善を報告している。

## 裏取り・注意点

- 公式記事に手法と実験の説明があり、公式実装READMEには学習・評価の手順が記載されている。README記載の環境要件はLinux、NVIDIA GPU、Python 3.10、uvで、データセット等のパス設定も必要。記事・READMEに記載された効果は著者らの報告として扱う。コードの実行やダウンロードは行っていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 公式技術記事: https://valeoai.github.io/lord/ ／ arXiv提出日: https://arxiv.org/abs/2612.09726 ／ 公式実装README: https://github.com/valeoai/lord

## 変更履歴

- 2026-12-28: 初回登録
