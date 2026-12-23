---
name: "LiYing（丽影）"
genre: "other"
url: "https://github.com/aoguai/LiYing"
repo: "aoguai/LiYing"
license: "AGPL-3.0"
stars: 4260
language: "Python"
created: "2024-08-03"
updated: "2026-11-16"
forks: 420
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 3
size_kb: 19139
archived: false
flags: []
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/0xGky/status/2135649610437706004"]
fetched_at: "2026-12-23T21:23:04.297055+00:00"
---

# LiYing（丽影）

## 出来ること

- 公式READMEによると、人物・顔の自動認識、角度補正、背景色の変更、証明写真の自動トリミング、写真のレイアウトができます。CLIには、写真種別・用紙サイズ・行列数・余白・裁ち落とし線などの設定項目もあります。READMEは、入力を一般的な要件に合う単独人物の肖像写真としており、複雑な写真では予期しない結果が起きる場合があると説明しています。

## 目的・背景

- 一般的な写真館の証明写真処理工程を自動化するための写真処理プログラムとして説明されています。READMEは、画像処理をローカルで実行し、完全オフラインで動作すると記載しています。

## 依存関係

- ソースから構築する場合は `pip install -r requirements.txt` を実行します。READMEには、AGPicCompress が mozjpeg と pngquant に依存し、pngquant は手動インストールが必要な場合があるとあります。処理には用途別のモデルが必要で、`LiYing/src/model` に置くか、CLIでモデルパスを指定します。

## 実行条件

- Windows向け整合パッケージはWindows 7 SP1およびWindows 10でテスト済みとREADMEに記載されています。Windowsでは最新のMicrosoft Visual C++ Redistributableが必要とされ、最低OS要件はWindows 7 SP1です。Windows 7では `onnxruntime==1.14.0`、`orjson==3.10.7`、`gradio==4.44.1` が必要との注記があります。GPU推論は任意で、CUDA・cuDNNと互換性のある `onnxruntime-gpu` が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Windows向け整合パッケージでは、READMEの例に従い `cd LiYing` の後に `run.bat ./images/test1.jpg` を実行します。WebUIは同じディレクトリで `run_webui.bat` を実行し、ブラウザーから `127.0.0.1:7860` にアクセスします。ソースから構築する場合は、リポジトリをcloneして `cd LiYing`、`pip install -r requirements.txt` を実行します。必要なモデルを `LiYing/src/model` に配置した後、`cd LiYing/src` から `python main.py --help` でCLIオプションを確認できます。

## 変更履歴

- 2026-12-23: 初回登録
