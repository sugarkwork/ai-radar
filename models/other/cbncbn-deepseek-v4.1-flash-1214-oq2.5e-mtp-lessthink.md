---
name: "DeepSeek-V4.1-Flash-1214-oQ2.5e-mtp-lessthink"
genre: "other"
url: "https://huggingface.co/CBNCBN/DeepSeek-V4.1-Flash-1214-oQ2.5e-mtp-lessthink"
model: "CBNCBN/DeepSeek-V4.1-Flash-1214-oQ2.5e-mtp-lessthink"
license: "mit"
flags: ["unverified"]
risk_notes: "作者の説明では各ベンチマークは1回実行。編集の効果と再現性は独立確認していない。指定モデルのREADMEを直接取得できず、実行条件や詳細手順は確認できていない。"
downloads: 408
likes: 0
created: "2026-12-19"
updated: "2026-12-22"
type: "model"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/crazyMLguy/status/2135489927962153247"]
fetched_at: "2026-12-22T23:50:34Z"
---

# DeepSeek-V4.1-Flash-1214-oQ2.5e-mtp-lessthink

## 出来ること

- 作者は、DeepSeek-V4.1-Flash-1214の2.5-bit MLX量子化モデルの重みを直接編集し、推論時の過剰な自己反省を抑える試みとして公開しています。ベンチマークのトークン削減率や性能への影響は作者の報告であり、独立実測ではありません。

## 目的・背景

- 作者は、推論設定で思考量を下げる代わりにモデルの重みを編集する手法を説明しています。Reddit投稿では、反省・方針変更に関する文と、そのまま実行する文との差から方向を測り、各層の残差ストリームへの書き込みからその方向を射影し、量子化モデル上の整数コードを反転すると述べています。

## 収録ファイル

- 指定されたHugging Faceモデルの配布ページと、作者投稿からリンクされた再現スクリプトがあります。配布ページのファイル一覧はこの確認では取得できていません。

## 実行条件

- 作者の投稿では、元モデルとしてmlx-community/DeepSeek-V4.1-Flash-1214-oQ2.5e-mtpを使用し、oMLX 0.8.6rc2、reasoning high、thinking budget 16K、MTP有効の設定で評価したと記載されています。必要なハードウェアや配布物の具体的な実行手順は確認できていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 作者投稿は、量子化済みモデルを直接編集し、元のmlx-communityリポジトリからアップロード内容を再現する小さなスクリプトがあると案内しています。詳細なコマンドやスクリプト内容はここでは確認できていません。編集済みモデルとスクリプトは指定リポジトリの配布ページからたどれます。

## 変更履歴

- 2026-12-23: 初回登録
