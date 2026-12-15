---
name: "lucidml/gta"
genre: "video-gen"
url: "https://huggingface.co/lucidml/gta"
model: "lucidml/gta"
license: "apache-2.0"
downloads: 431
likes: 24
created: "2026-11-10"
updated: "2026-11-14"
flags: []
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
risk_notes: ""
sources: ["https://x.com/Machinedelusion/status/2121003352410689977"]
fetched_at: "2026-12-15T07:40:27Z"
---

# lucidml/gta

## 出来ること

- 公式モデルカードによると、開始画像1枚とキー入力から動画を1フレームずつ生成し、ブラウザーへ配信する対話型ワールドモデル。GTAモデルにはテキスト入力がなく、ゲームエンジンではなくモデルがフレームを生成すると作者は説明している。実用性能や再現性は独立検証していない。

## 目的・背景

- 作者はSummaryformerと呼ぶ構成を説明している。各フレームを生の潜在トークンと96個の要約トークンで処理し、直近2フレームは全体を保持、より古いフレームは要約のみを保持する。開始画像はメモリ内に保持される。これはモデルカード上の設計説明であり、効果の独立実測ではない。

## 収録ファイル

- モデルカード記載では、モデル重み serve_ckpts/gta_model.pt、オートエンコーダ重み sae_compact.pt、潜在統計ファイル、FastAPIサーバー summary_server.py、推論コード、モデル実装、メモリバッファ実装などを含む。学習コードは含まれない。

## 実行条件

- モデルカード記載の要件はCUDA GPU、Python、torch（FlexAttentionとtorch.compile）、numpy、fastapi、uvicorn、pillow、av、imageio。flash_attnは任意。CUDAのみ対応と記載。GPUプロセス1つにつき同時に1人を処理し、セッションは最大4096フレームIDまたは既定180秒で終了する。ブラウザークライアントはリポジトリに含まれない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 日本語対応はモデルカードで確認できず不明。GTAモデルはテキスト入力なしと記載され、操作はキー入力。（出典: https://huggingface.co/lucidml/gta）

## 使い方

- モデルカード記載の手順: `hf download lucidml/gta --local-dir gta`、`cd gta`、`python summary_server.py`。サーバーは `0.0.0.0:3002` で起動する。開始画像は `POST /z0/{user_id}` のフォームフィールド `z0_image` で送信し、`WS /ws/{user_id}` で接続する。WebSocketへ押下中のキーを示すJSONを送信する。起動時に重みのロード、コンパイル、ウォームアップがあるため初回起動に時間がかかると作者は記載している。

## 変更履歴

- 2026-12-15: 初回登録
