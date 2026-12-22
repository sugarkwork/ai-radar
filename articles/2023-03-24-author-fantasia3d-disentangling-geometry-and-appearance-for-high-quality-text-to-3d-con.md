---
name: "Fantasia3D: Disentangling Geometry and Appearance for High-quality Text-to-3D Content Creation"
genre: "article"
url: "https://fantasia3d.github.io/"
published: "2023-03-24"
flags: ["unverified"]
risk_notes: "unverified。実機での実行や独立した再現確認はしていない。READMEはUbuntu 20.04、PyTorch 1.12.1+cu113を示し、RTX 3090・4090、A100、V100をテスト済みGPUとして挙げる。8 GPU向けの設定を4 GPU以下で使うと、バッチサイズが小さくなり公式結果を再現できない場合があると配布者が説明している。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/cutetoxicguy/status/2134317844577870316"]
fetched_at: "2026-12-21T18:03:06.287992+00:00"
---

# Fantasia3D: Disentangling Geometry and Appearance for High-quality Text-to-3D Content Creation

## テーマ

- Fantasia3Dのテキストから3Dアセットを生成する方式。形状の最適化と表面外観の学習を分け、DMTetによる形状表現とBRDFによる材質表現を扱う。

## 著者の主張

- 公式プロジェクトページの説明では、DMTetを3D楕円体から初期化し、抽出したメッシュを複数視点からレンダリングする。形状段階では法線マップをStable Diffusionの形状表現に用い、学習初期には物体マスクも使う。外観段階では空間変化するBRDFを導入して表面材質を学習する。ページはテキストのみの生成例と、利用者が与えた3Dモデルを初期値にするユーザー誘導生成例を掲載している。READMEでは、形状・外観それぞれの設定例とGPU数別のサンプルを案内し、8 GPU向け設定を少ないGPU数で用いると結果が一致しない場合があると説明している。これらは著者・配布者の説明であり、独立実測ではない。

## 裏取り・注意点

- 公式READMEでUbuntu 20.04をシステム要件として示し、RTX 3090、RTX 4090、A100、V100をテスト済みGPUとして列挙している。PyTorch 1.12.1+cu113とrequirements.txtを使う導入手順、およびDockerイメージを使う選択肢が掲載されている。READMEは依存パッケージの導入が失敗する可能性にも触れている。実用性・再現性はこの登録では検証していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 公式プロジェクトページ、公式GitHubリポジトリのREADME、著者らのarXiv論文ページを参照。

## 変更履歴

- 2026-12-22: 初回登録
