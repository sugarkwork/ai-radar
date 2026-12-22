---
name: "White Whale"
genre: "model-serving"
url: "https://github.com/theogravity/white-whale"
flags: ["unverified"]
risk_notes: "ベンチマークは作者が記載した測定結果で、独立検証は未確認。記載された構成での再現性も未確認。"
repo: "theogravity/white-whale"
stars: 8
forks: 1
open_issues: 0
size_kb: 123839
language: "LiveScript"
created: "2026-11-27"
updated: "2026-12-22"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/crazyMLguy/status/2135174261128286618"]
fetched_at: "2026-12-22T01:08:48.190126+00:00"
---

# White Whale

## 出来ること

- 公式READMEでは、DeepSeek V4.1 Flash 1214のDiffbot EXL3 3bpwモデル向けに調整したRust・CUDA推論エンジンと説明されている。長いコンテキスト、複数セッション、prefix caching、RAM・ディスクへのKV offload、画像入力に対応すると記載。Anthropic Messages、OpenAI Chat Completions、OpenAI ResponsesおよびDeepSeek互換のAPIを提供する。ベンチマーク値は作者による記載であり、独立測定ではない。

## 目的・背景

- READMEは、同一チェックポイント・同一の2基のGPUで作者が調整したvLLM構成と比較した結果を掲載している。たとえば約32Kコンテキストの単一クライアントdecodeはWhite Whale 603 tok/s、vLLM 276 tok/s、約128Kでは456対261 tok/s、約400Kでは423対265 tok/s。約4K・6クライアントの集計decodeは902対702 tok/s。READMEによるとWhite Whaleの測定日は2026-12-21で、vLLM値は2026-12-16または2026-12-20の測定であり、再実行した比較ではない。

## 依存関係

- README記載の構成はNVIDIA RTX PRO 6000 Blackwell 2基（各96 GB、sm_120）、DockerとNVIDIA Container Toolkit、および指定モデルパック。モデルパックは約328 GiBで、prefix・live-swap用に約192 GiBのNVMe領域が必要とされる。ホストRAMは256 GBでテスト済み。192 GB・128 GB向け設定もREADMEに案内がある。

## 実行条件

- READMEの要件表では、ドライバー615.71.09（CUDA 13.4と報告、CUDA 13.5 runtimeを実行）、Docker 29.10.1、Compose v5.8.0、NVIDIA Container Toolkit 1.20.2をテスト済みとしている。起動時に指定GPU構成を要求し、別GPUもホスト上に置けるがWW_GPUSで使用する2基を選ぶ。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの「Run without cloning」では、まずHugging Face CLIで指定revisionのモデルを取得する。次に空の作業ディレクトリへREADME掲載の環境変数を設定した.envを作成し、WW_API_KEY、WW_GPUS、WW_MODEL_DIR、WW_HOST_PREFIX_DIRを指定してchmod 600を実行する。prefix領域を作成して権限を設定し、README掲載のcompose.ymlを保存して起動する流れ。モデル取得には約328 GiBが必要と記載されている。

## 変更履歴

- 2026-12-22: 初回登録
