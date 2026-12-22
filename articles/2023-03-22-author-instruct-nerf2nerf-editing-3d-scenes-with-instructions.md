---
name: "Instruct-NeRF2NeRF: Editing 3D Scenes with Instructions"
genre: "article"
url: "https://instruct-nerf2nerf.github.io/"
published: "2023-03-22"
flags: ["unverified"]
risk_notes: "手順・機能・VRAM値は著者らの公式資料に記載された内容で、こちらで実機動作や再現性を独立確認したものではありません。公開日はプロジェクトページに日付の明記がないため、著者のarXiv初回投稿日を記載しています。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/cutetoxicguy/status/2135019966860611802"]
fetched_at: "2026-12-21T19:42:16.090261+00:00"
---

# Instruct-NeRF2NeRF: Editing 3D Scenes with Instructions

## テーマ

- テキスト指示と画像条件付き拡散モデルInstructPix2Pixを使い、学習済みNeRFのシーンを編集する方法。対象はInstruct-NeRF2NeRFの公式プロジェクト記事。

## 著者の主張

- 公式プロジェクトページの説明では、学習中のNeRFを訓練視点からレンダリングし、その画像をInstructPix2Pixで指示に沿って編集して訓練データ画像と置き換え、NeRFの学習を続ける。公式READMEはNerfstudio上での利用手順として、まずnerfactoを学習し、そのチェックポイントをin2nに読み込ませて指示文とともに実行する方法を示す。README記載のメモリ目安は通常構成約15 GB、軽量構成約12 GB・約10 GBで、軽量構成は性能低下の可能性がある。これらは著者らの資料に記載された説明・目安。

## 裏取り・注意点

- 公式プロジェクトページで反復編集の手順と秋・雪・夕景などの作例を確認。公式READMEでNerfstudio依存、PyTorchとtinycudann、nerfactoからin2nへ進む実行手順、画像解像度やVRAMに関する注意を確認した。公式資料が説明する機能・設定であり、実機での動作や再現性は未確認。投稿文にある元画像を参照として使う説明はREADMEの該当箇所では確認できなかったため、記事の手順としては公式プロジェクトページに記載された範囲を掲載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 公式プロジェクトページ: https://instruct-nerf2nerf.github.io/\n公式リポジトリREADME: https://github.com/ayaanzhaque/instruct-nerf2nerf\narXiv書誌情報（初回投稿日）: https://arxiv.org/abs/2303.12789

## 変更履歴

- 2026-12-22: 初回登録
