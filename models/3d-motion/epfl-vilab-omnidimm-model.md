---
name: "OmniDiMM"
genre: "3d-motion"
url: "https://huggingface.co/EPFL-VILAB/OmniDiMM-model"
model: "EPFL-VILAB/OmniDiMM-model"
license: "apache-2.0"
downloads: 0
likes: 0
created: "2026-06-18"
updated: "2026-12-14"
flags: []
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2131766024152510705"]
fetched_at: "2026-12-27T08:48:55Z"
---

# OmniDiMM

## 出来ること

- 公式資料では、テキスト、RGB画像、深度、法線、エッジ、マスク、特徴マップ、メッシュ、Gaussian splat、NeRF、ボクセル、UDF、バウンディングボックスなどの間でany-to-any予測を行うモデルと説明されています。画像から3D表現を生成するほか、粗いモダリティを条件にした生成、オブジェクトのパーツ分解、ビューやオブジェクトの検索などを挙げています。これらは公式資料に記載された機能説明であり、独立した実機検証結果ではありません。

## 目的・背景

- 異なる1D・2D・3D表現をモダリティ別のtokenizerでトークン化し、同じ空間でmasked modelingを行う設計です。公式資料は、3Dモダリティ用tokenizerを用意し、各表現間の予測を可能にする方法として説明しています。

## 収録ファイル

- Hugging Faceのモデルページには学習済みcheckpointと補助的なテキスト・pose資産があると記載されています。モデルカードはa2a（1B any-to-any）とsr（RGB super-resolution）のcheckpointを案内し、tokenizer checkpointは別の公式配布ページに分けています。Hugging Faceページ記載のライセンスはApache-2.0です。

## 実行条件

- 公式GitHub READMEでは、CUDA GPUが必要で、単一のH100で実行したと記載されています。pipでのセットアップ例はPython 3.10、CUDA 12.4、git、nvccを前提にしています。READMEはDockerfileの利用も推奨しています。checkpoint群は合計15.2 GB、tokenizer suiteは31.9 GBとREADMEに記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式READMEの例では、`ModelSuite.load`にa2a checkpointを渡してsuiteを作成し、入力条件とgeneration chainを定義して実行します。任意の画像を入力にする場合は`from_image`、メッシュは`from_raw`、テキストは`from_text`などの条件作成方法が説明されています。セットアップ、追加依存、配布資産の取得方法は公式READMEを参照してください。

## 変更履歴

- 2026-12-27: 初回登録
