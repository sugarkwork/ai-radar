---
name: "Volta 12X AmPLIfy: Inkling 2 Smallを12枚のV100で動かすサーバー実装"
genre: "model-serving"
url: "https://github.com/ProprietaryLegal/Volta-12X-AmPLIfy-Inkling-2-Small-NVFP4-12xV100-SXM2-PP3xTP4"
repo: "ProprietaryLegal/Volta-12X-AmPLIfy-Inkling-2-Small-NVFP4-12xV100-SXM2-PP3xTP4"
license: "Apache-2.0"
stars: 0
language: "Python"
created: "2026-12-26"
updated: "2026-12-28"
forks: 0
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 1328
archived: false
flags: ["unverified"]
risk_notes: "READMEは速度測定を2026-12-26に実施し、その後drafterを修正したと記載。修正後に速度表を再測定していないため、掲載速度が修正後の版でも再現するかは未確認。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/ai_hakase_/status/2137483954584187199"]
fetched_at: "2026-12-28T16:16:25.146273+00:00"
---

# Volta 12X AmPLIfy: Inkling 2 Smallを12枚のV100で動かすサーバー実装

## 出来ること

- READMEによると、12枚の32 GB Tesla V100-SXM2上でInkling 2 Smallを提供するサーバーを構築できます。READMEには、新規128,000トークンの入力で初回応答まで平均11.56秒、127,642トークンからのチャットでlegal textを277.0 tokens/s、codeを383.0 tokens/sとする測定結果が記載されています。これらは著者による報告値です。

## 目的・背景

- V100にはネイティブNVFP4命令がない環境で、重みの配置やレイヤー間の待ち時間などを調整してInkling 2 Smallを動かす構成を公開しています。READMEは測定条件と実行回数を説明しています。測定後にdrafterを修正したものの、修正後の速度表は再測定していないと記載されています。

## 依存関係

- README記載: Python 3.12、uv、CUDA 12.4、GCC 13、およびCUDA 12.8 runtimeをサポートするドライバー。

## 実行条件

- README記載: x86-64 Linux、NVLinkで4枚ずつ接続されたV100のグループ3組、起動時に利用可能なホストメモリ130 GiB以上、ディスク空き容量約400 GB。CUDA_VISIBLE_DEVICESには、指定順の12枚のGPU UUIDを設定します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載手順: リポジトリをcloneし、ディレクトリへ移動して `scripts/install.sh` を実行します。READMEによると、このスクリプトはGPUのアイドル状態を確認し、カーネルをビルドし、重みをダウンロードして検証した後、ローカルテストとサーバー起動、HTTPリクエスト2件の確認を行います。

## 変更履歴

- 2026-12-28: 初回登録
