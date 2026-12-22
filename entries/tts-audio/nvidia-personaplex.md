---
name: "PersonaPlex"
genre: "tts-audio"
url: "https://github.com/NVIDIA/personaplex"
repo: "NVIDIA/personaplex"
stars: 12534
forks: 1687
open_issues: 76
size_kb: 5125
language: "Python"
created: "2026-01-05"
updated: "2026-11-30"
archived: false
license: "MIT"
commits_30d: 4
commits_90d: 5
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2135073565380694142"]
fetched_at: "2026-12-22T00:31:23.265095+00:00"
---

# PersonaPlex

## 出来ること

- READMEでは、テキストのロールプロンプトと音声によるボイス条件付けを使う、リアルタイムの全二重 speech-to-speech 対話モデルと説明されている。対話サーバーと、入力WAVから出力WAV・テキストを生成するオフライン用スクリプトが案内されている。性能や対話品質はREADMEの説明であり、独立した実測結果ではない。

## 目的・背景

- 音声とテキストのプロンプトによって、対話時の役割と声を制御することを目的とする。READMEによると、Moshiアーキテクチャと重みを基盤とし、合成および実会話のデータで学習したモデル。

## 依存関係

- READMEの前提条件はOpus音声コーデックの開発ライブラリ。CPUオフロードを使う場合は`accelerate`パッケージが必要。Blackwell GPU向けにはREADMEにPyTorch関連パッケージの追加インストール例がある。

## 実行条件

- READMEにはUbuntu/DebianおよびFedora/RHELでのOpus開発ライブラリ導入例がある。モデルライセンスをHugging Face上で受諾し、認証用の`HF_TOKEN`を設定する手順が示されている。GPUメモリが不足する場合は`--cpu-offload`を使えると説明されている。必要なGPU容量などの詳細条件はREADMEの提示内容だけでは特定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: 1) Opus開発ライブラリを導入する。Ubuntu/Debianでは`sudo apt install libopus-dev`、Fedora/RHELでは`sudo dnf install opus-devel`。2) リポジトリを取得し、`pip install moshi/.`を実行する。Blackwell GPUではREADME記載のPyTorchインストール例も確認する。3) Hugging Faceでモデルライセンスを受諾し、`HF_TOKEN`を設定する。4) `SSL_DIR=$(mktemp -d); python -m moshi.server --ssl "$SSL_DIR"`でサーバーを起動し、ローカルではブラウザーから`localhost:8998`を開く。GPUメモリが足りない場合は`--cpu-offload`を追加する。これは公式READMEの手順であり、この環境での実行確認を示すものではない。

## 変更履歴

- 2026-12-22: 初回登録
