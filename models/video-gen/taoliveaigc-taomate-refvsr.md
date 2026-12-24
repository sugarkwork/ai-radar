---
name: "TaoMate-RefVSR"
genre: "video-gen"
url: "https://huggingface.co/TaoLiveAIGC/TaoMate-RefVSR"
model: "TaoLiveAIGC/TaoMate-RefVSR"
license: "other"
downloads: 27753
likes: 20
created: "2026-12-10"
updated: "2026-12-17"
flags: ["unverified"]
risk_notes: "配布ページはMiniMax H3 Community Licenseに従うと記載し、利用告知では学術研究・デモ用途向け、商用利用不可、地域および用途の制限ありとしている。利用前に同ライセンスの条件を確認すること。独立した実機検証は確認していない。"
type: "model"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/sep_is_heim/status/2133823862588784837"]
fetched_at: "2026-12-24T08:44:11.068952+00:00"
---

# TaoMate-RefVSR

## 出来ること

- 参照画像で見た目や細部を導きながら動画を2Kへ超解像するモデル。配布ページでは、480pから2560×1440への3倍処理や、720pから2Kへの2倍処理を例示している。

## 目的・背景

- TaoLiveAIGC Teamによる、MiniMax H3 Ref2VAを基盤にした参照画像対応の2段階動画超解像モデル。配布ページの説明では、動画とプロンプトに加えて複数の参照画像を利用でき、対応する高解像度の先頭フレームを任意で指定できる。

## 収録ファイル

- `adapter.safetensors`（生成器LoRA）、`upsampler.safetensors`（潜在アップサンプラー）、`config.json`を掲載。配布ページは推論用のリリースであり、学習状態、データセット、ベースモデル重みは含まないと説明している。

## 実行条件

- MiniMax H3 Ref2VAのベースモデル構成が別途必要。ページの手順では、指定リビジョンのMiniMax-H3から`Ref2VA/*`を取得し、TaoMate-RefVSRの3ファイルと組み合わせる。全動画を各ステップで処理するため、動画の長さと解像度に応じてメモリ使用量が増える。ライセンスはMiniMax H3 Community Licenseの制限に従う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- Hugging Face CLIで対象モデルから`adapter.safetensors`、`upsampler.safetensors`、`config.json`を取得し、MiniMax-H3の指定リビジョンから`Ref2VA/*`を取得する。ページ掲載の`infer.py`例では、入力動画、出力先、ベースモデルのルート、重みディレクトリ、プロンプトファイルを指定し、`--ref`を複数回指定して参照画像を渡す。例では480p入力に`--scale 3 --size 2560x1440`を設定している。

## 変更履歴

- 2026-12-24: 初回登録
