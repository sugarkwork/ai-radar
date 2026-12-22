---
name: "Style-Bert-VITS2"
genre: "tts-audio"
url: "https://github.com/litagin02/Style-Bert-VITS2"
repo: "litagin02/Style-Bert-VITS2"
license: "AGPL-3.0"
stars: 1449
language: "Python"
created: "2023-12-01"
updated: "2025-12-07"
forks: 229
open_issues: 84
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 14062
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135042863406961014"]
fetched_at: "2026-12-22T00:39:10.397830+00:00"
---

# Style-Bert-VITS2

## 出来ること

- 入力テキストから音声を合成し、感情や発話スタイルを強さを含めて制御できるとREADMEに記載されています。学習、データセット作成、スタイル生成、モデルのマージ、ONNX変換、APIサーバーにも対応するとREADMEが説明しています。これらはREADMEの機能説明であり、独立した実測結果ではありません。

## 目的・背景

- READMEによると、Bert-VITS2 v2.1およびJapanese-Extraを基に、感情や発話スタイルを制御できるようにしたプロジェクトです。

## 依存関係

- READMEのソース導入手順では、Git、Python環境、uv（任意。pipでも可）、PyTorch、torchaudio、requirements.txtの依存パッケージを使います。

## 実行条件

- READMEは各UIとAPIサーバーについて、Windowsコマンドプロンプト、WSL2、Ubuntu Desktopで動作確認したと記載しています。音声合成のみならCPUでも動作し、学習にはNVIDIA GPUが必要と説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のソース導入手順: uvを導入し、公式リポジトリをcloneして移動、`uv venv venv`で仮想環境を作成して`venv\Scripts\activate`で有効化します。続けて`uv pip install "torch<2.4" "torchaudio<2.4" --index-url https://download.pytorch.org/whl/cu118`、`uv pip install -r requirements.txt`、`python initialize.py`を実行します。音声合成エディターは`Editor.bat`または`python server_editor.py --inbrowser`で起動するとREADMEに記載されています。

## 変更履歴

- 2026-12-22: 初回登録
