---
name: "ModelScope GPU Guide"
genre: "model-serving"
url: "https://github.com/mingzi206-gh/modelscope-gpu-guide"
repo: "mingzi206-gh/modelscope-gpu-guide"
flags: ["unverified"]
risk_notes: "無料 GPU の提供条件・実際の GPU は利用時に確認が必要。Cloudflare Quick Tunnel は公式資料上 SSE 非対応で、ストリーミングには SSE 対応の HTTPS 入口が必要。README に記載の過去の成功は再現を保証しない。"
stars: 20
forks: 3
open_issues: 0
size_kb: 85
language: "Python"
created: "2026-11-10"
updated: "2026-11-10"
archived: false
license: "MIT"
commits_30d: 2
commits_90d: 2
commit_cadence: "monthly"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/mingzi206/status/2120026291844071561"]
fetched_at: "2026-11-27T05:33:39.515310+00:00"
---

# ModelScope GPU Guide

> 出典の確認日時: 2026-11-27 05:33 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- ModelScope Notebook の GPU 上に選択した GGUF モデルと Ollama をデプロイし、Bearer 認証付きの OpenAI Chat Completions 互換 /v1 API として公開する。接続情報をローカルへ取り込み、付属クライアントまたは互換クライアントから利用できる。Magpie は任意。

## 目的・背景

- ローカル PC に GPU を用意せず、クラウド GPU 上のモデルをローカルクライアントから利用するためのガイドとスクリプト。README は、2026-11-09 の実デプロイで原版 A10 → Magpie の経路が成功した一方、整理後のスクリプトではローカル検証のみで GPU 全工程を再実行していないと説明している。

## 依存関係

- ローカル側は Windows、Linux または macOS、Python 3.10 以降、ターミナル、クラウド HTTPS 入口へのネットワークが必要。Notebook 側はログイン済み ModelScope アカウント、利用可能な GPU 枠、Linux x86_64 NVIDIA/CUDA 環境が必要。Ollama と cloudflared はスクリプトが固定バージョンを使用し、モデル重みは別途ダウンロードする。

## 実行条件

- README に記載された実行経路は Linux x86_64 NVIDIA/CUDA。AMD はスクリプトの対応範囲外。無料枠や GPU 型番は割当時に確認する。Cloudflare Quick Tunnel では SSE に制約があるため、ストリーミングが必要な場合は SSE 対応の HTTPS 入口を用意する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得してルートで `python3 scripts/bootstrap.py` を実行。Notebook に同じソースを配置し、GPU・容量を確認してから `cloud.py inspect`、`configure --preset <preset>`、`runtime`、`deploy`、`start`、`warmup` の順に実行する。生成された `connection.json` を安全にローカルへ移し、`verify.py` で接続と応答を確認する。README は、実際の GPU リソース・選択モデル・HTTPS 入口に応じた確認を求めている。

## 変更履歴

- 2026-12-05: 初回登録
