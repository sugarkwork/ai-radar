---
name: "Radeon AI PRO R9700向けDeepSeek V4.1 Flash／Qwen Flash-Nextローカル推論構成"
genre: "model-serving"
url: "https://github.com/mikoskinen/r9700-exact-serving"
repo: "mikoskinen/r9700-exact-serving"
license: "Apache-2.0"
stars: 10
language: "Shell"
created: "2026-11-13"
updated: "2026-12-07"
forks: 0
open_issues: 2
commits_30d: 59
commit_cadence: "daily"
commits_90d: 78
size_kb: 73754
archived: false
flags: ["unverified"]
risk_notes: "READMEに掲載された性能値やバッチ間の出力一致はリポジトリ作者の報告であり、独立した実測としては確認していません。利用には記載のAMD GPU構成、モデルファイル、コンテナイメージ等が必要です。添付READMEはDeepSeekの起動例の途中で終わっているため、手順全体は確認できていません。"
type: "repo"
added: "2026-12-13"
first_seen: "2026-12-13"
sources: ["https://x.com/ai_hakase_/status/2121468676838670448"]
fetched_at: "2026-12-13T18:21:19.831595+00:00"
---

# Radeon AI PRO R9700向けDeepSeek V4.1 Flash／Qwen Flash-Nextローカル推論構成

## 出来ること

- READMEは、DeepSeek V4.1 FlashおよびQwen Flash-NextをAMD Radeon AI PRO R9700上でローカル推論サーバーとして動かす構成を説明しています。4枚構成のQwen、4枚または2ノード8枚構成のDeepSeekに対応する構成例が記載されています。性能値と出力一致の記述は作者の報告です。

## 目的・背景

- 長い会話、コーディングエージェント、繰り返しのツール利用を想定して、AMD GPUまたはEPYCホスト上での大規模MoEモデル運用やマルチGPU PCIe構成の調整を記録したリポジトリです。

## 依存関係

- README記載の構成では、AMD Radeon AI PRO R9700 GPU、C++/HIP版radianceとradiance-exl3プラグイン、LiteLLM proxyを利用します。モデルファイルは別途用意する構成です。

## 実行条件

- 記載されたハードウェア例は、4枚のR9700（各32 GB）、AMD EPYC 7302P、512 GB RAMです。DeepSeekの8枚構成は2ノードとRDMAリンクを使用します。README記載の起動例はDocker、AMDデバイス、モデルディレクトリ等を前提としています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、まず `git clone https://github.com/mikoskinen/r9700-exact-serving.git` で取得し、リポジトリに移動します。Qwenの例は、モデルを `~/models/flashnext-exl3` に置き、README掲載の `docker run` コマンドでコンテナを起動します。DeepSeekの例は2ノードでsidecar生成スクリプトを実行した後、ノード別の起動設定を行います。添付READMEのDeepSeek起動コマンドは途中で切れているため、完全な手順はここでは確認できません。

## 変更履歴

- 2026-12-13: 初回登録
