---
name: "Volta 12X AmPLIfy: DeepSeek-V4.1-Flash-1214 on twelve V100-SXM2 32 GB cards"
genre: "model-serving"
url: "https://github.com/ProprietaryLegal/Volta-12X-AmPLIfy-DeepSeek-V4.1-Flash-1214-NVFP4-12xV100-SXM2-PP3xTP4"
repo: "ProprietaryLegal/Volta-12X-AmPLIfy-DeepSeek-V4.1-Flash-1214-NVFP4-12xV100-SXM2-PP3xTP4"
license: "Apache-2.0"
stars: 19
language: "Python"
created: "2026-11-18"
updated: "2026-12-20"
forks: 0
open_issues: 0
commits_30d: 21
commit_cadence: "daily"
commits_90d: 30
size_kb: 2209
archived: false
flags: ["unverified"]
risk_notes: "ベンチマーク値と構成の動作はREADMEで作者が測定・報告したもの。独立した再現確認はしていない。README本文が「How it works」の途中で終わっているため、後続の手順や条件は確認できない。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ai_hakase_/status/2134273804129984930"]
fetched_at: "2026-12-21T20:42:34.382561+00:00"
---

# Volta 12X AmPLIfy: DeepSeek-V4.1-Flash-1214 on twelve V100-SXM2 32 GB cards

## 出来ること

- READMEでは、12枚のTesla V100-SXM2 32 GB上でDeepSeek-V4.1-Flash-1214を動かす構成を説明している。PP3×TP4の配置、NVFP4形式のルーティング専門家、DSpark speculative decoding、vLLMのOpenAI・Anthropic APIを挙げている。性能表は作者が自前のベンチマークで測定したと記載している。

## 目的・背景

- V100 12枚での推論サービング構成と、変更用キットおよびベンチマーク結果を共有するリポジトリ。READMEによると、エンジンはPLI Labsが改変した1Cat-vLLMのコピーで、変更ファイルはkit/に収録されている。重みとコンパイル済みライブラリは含まず、READMEはこのリポジトリ自体が何もダウンロードしないとしている。

## 依存関係

- README記載の条件は、V100-SXM2 32 GBカード12枚を4枚構成のNVLinkボード3台に配置すること、ベースエンジン1Cat-vLLMのコミットf20d155とPP3KIT23-over-cutキット、Python 3.12、CUDA 12.x。READMEはCUDA 13ではVoltaが外されたとしている。重みは別のHugging Face配布物を指定しており、変換は非公開ツールによると説明している。

## 実行条件

- README記載では、各ボード内でtensor parallelismを行い、pipeline間の受け渡しはPCIeを使う。冷却、PCIe ACS redirectの解除、NCCL_P2P_LEVEL=PXBの設定、ボード内rank順の固定を条件・注意点として挙げている。READMEはカード間コピーの誤りを避けるため、各自のPCIeトポロジーで全メッセージ比較を行うよう記している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 提示されたREADME範囲には完全な起動手順はない。READMEはエンジンの準備についてengine/README.md、キットの変更内容についてkit/PP3KIT23-over-cut/README.mdを参照している。

## 変更履歴

- 2026-12-22: 初回登録
