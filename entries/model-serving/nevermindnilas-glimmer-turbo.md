---
name: "glimmer-turbo"
genre: "model-serving"
url: "https://github.com/NevermindNilas/glimmer-turbo"
repo: "NevermindNilas/glimmer-turbo"
stars: 37
forks: 5
open_issues: 2
size_kb: 309
language: "Python"
created: "2026-12-19"
updated: "2026-12-20"
archived: false
license: "MIT"
commits_30d: 12
commits_90d: 12
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2134893391590679002"]
fetched_at: "2026-12-21T11:51:37.219979+00:00"
---

# glimmer-turbo

## 出来ること

- Muse Glimmer 1.5 30B INT4とDFlash2 drafter向けにllama.cppを拡張する。Web UIとOpenAI互換APIを提供する。作者の公開プロンプト測定では生成速度は全体で192 tokens/s、stockは113 tokens/s。高速経路はq8_0キャッシュ向けで、同時リクエストが増えると通常のdraft処理に戻る。

## 目的・背景

- INT4重みの格納形式の圧縮、複数候補を木構造で検証する投機的デコード、CUDAカーネルの融合で推論時の処理を削減する。速度は入力内容や環境に依存する。作者の測定では一部の回答で300 tokens/sに達するが平均値ではない。同一seedでもstockと生成文は一致しない。

## 依存関係

- Linux、24 GB NVIDIA GPU、NVIDIAドライバー、CUDA toolkit、git、cmake、curl、C++コンパイラ。CUDA 13.5でテストしたと作者は記載。モデルとdrafterはインストーラーが取得する。モデルはApache 2.0およびMetaの利用条件に従う。

## 実行条件

- 作者がテストしたGPUはRTX 3090。RTX 30以降はビルドできる見込みとされるが、AMDとWSLは未検証。約19 GBの空きディスクが必要。プロジェクトはMIT。画像・動画入力には別途mmprojが必要。サーバーは既定でパスワードがないため、ネットワーク公開前にAPIキーを設定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Linuxで必要な依存関係を用意し、`git clone https://github.com/NevermindNilas/glimmer-turbo && cd glimmer-turbo`、`./install.sh`、`./run.sh` の順に実行する。既存モデルを使う場合は両スクリプトに `MODELS=/path/to/folder` を指定する。別端末で `python3 bench/bench.py mycard` を実行するとベンチマークを取得できる。

## 変更履歴

- 2026-12-22: 初回登録
