---
name: "Qwen3.8-27B on Intel Arc Pro B70"
genre: "model-serving"
url: "https://github.com/Danmoreng/intel-b70-qwen38-vllm"
repo: "Danmoreng/intel-b70-qwen38-vllm"
license: "MIT"
stars: 10
language: "Python"
created: "2026-09-12"
updated: "2026-11-20"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 100
size_kb: 19238
archived: false
flags: ["unverified"]
risk_notes: "公開プロファイルは参照ホストで検証済みとREADMEに記載されているが、適格化済みDockerイメージとコンパイル済みバイナリはローカル成果物で、READMEに示された手順だけでは新規ホスト上で即時再現できない。READMEは散発的なBCS GPUメモリ障害が未解決と明記している。性能値は2026-11-14の特定構成・測定条件に限られ、一般的な性能や精度を保証しない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ai_hakase_/status/2124247741639381115"]
fetched_at: "2026-12-26T16:06:45.474838+00:00"
---

# Qwen3.8-27B on Intel Arc Pro B70

## 出来ること

- 単一の32 GB Intel Arc Pro B70でQwen3.8-27Bの推論サービスを構築し、OpenAI互換API経由でチャット、reasoning、tool calls、画像、動画を扱う構成を提供する。README記載の現行プロファイルはEXL3 4.00 bpw、vLLM 0.33.0、Torch 2.15.0+xpu、入力・出力合計262,144トークン、MTPによる3 draft tokens、GPU FP8 KVとホストRAM 12 GiBのprefix cache。

## 目的・背景

- Intel Arc Pro B70上でQwen3.8-27Bを運用するための固定プロファイル、起動用スクリプト、設定・運用・測定の資料をまとめている。READMEは参照ホスト向け構成を公開し、新しいホストやソースビルドではINSTALLATION.mdを参照するよう案内している。

## 依存関係

- READMEのクイックスタートには、ローカルにある適格化済みDockerイメージ、Dockerからの/dev/driアクセス、Python 3、systemd user session、curl、jqが必要と記載。モデル取得スクリプト、GPU電力上限設定、user serviceの導入も手順に含まれる。新規ホストではINSTALLATION.mdの要件を確認する必要がある。

## 実行条件

- README記載の現行プロファイルはIntel Arc Pro B70 1基（32 GB）、電力上限180 W。vLLM 0.33.0、Torch 2.15.0+xpuを使用する。クイックスタートは正確な適格化済みイメージがローカルにあることを前提とし、別ホストやソースビルドには別途インストール手順が必要。

対応言語: READMEの例は英語のJavaScriptコード生成要求。機能の対応自然言語一覧はREADMEに記載なし。（出典: https://github.com/Danmoreng/intel-b70-qwen38-vllm）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリのチェックアウト先で、初回のみ`.env.example`を`.env`へコピーし、`./scripts/download-model.sh`、`./scripts/set-power-limit.py`、`./scripts/install-user-service.sh`を実行する。モデル読み込み後にREADME記載のreadiness確認を行い、OpenAI互換APIへJSON形式のchat completionリクエストを送る。電力制御ファイルへの書き込み権限が必要。

## 変更履歴

- 2026-12-26: 初回登録
