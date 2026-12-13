---
name: "Volta Max uPLIft: DeepSeek-V4.1-Flash-1017 on 8×V100-SXM2"
genre: "model-serving"
url: "https://github.com/ProprietaryLegal/Volta-Max-uPLIft-FP4-DeepSeek-V4.1-Flash-1017-NVFP4-8xV100-SXM2-PP2xTP4"
repo: "ProprietaryLegal/Volta-Max-uPLIft-FP4-DeepSeek-V4.1-Flash-1017-NVFP4-8xV100-SXM2-PP2xTP4"
license: "Apache-2.0"
stars: 27
language: "Python"
created: "2026-11-10"
updated: "2026-11-19"
forks: 0
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 11
size_kb: 10303
archived: false
flags: ["unverified"]
risk_notes: "性能・品質の測定値はREADMEに記載された作者側の報告であり、独立検証はしていない。READMEが案内する配布パッケージの内容・取得条件、および記載構成の第三者環境での再現性は未確認。"
type: "repo"
added: "2026-12-13"
first_seen: "2026-12-13"
sources: ["https://x.com/ai_hakase_/status/2121424131857981487"]
fetched_at: "2026-12-13T05:25:40.469977+00:00"
---

# Volta Max uPLIft: DeepSeek-V4.1-Flash-1017 on 8×V100-SXM2

## 出来ること

- READMEによると、この構成は8枚のV100-SXM2 32 GBを2段のパイプラインに分け、各段で4-way tensor parallelを使い、DeepSeek-V4.1-Flash-1017のルーティング済みexpertをNVFP4または圧縮表現でGPUメモリに載せて推論する。README記載の既定構成は15,360個のrouted expert中5,936個をNVFP4、残りをIQ2-class recordsで保持する。vLLM互換API、Anthropic Messages endpoint、DSpark speculative decodingなども記載されている。性能値は作者による測定報告。

## 目的・背景

- READMEは、Volta sPLItエンジンを基盤に、このビルドでrouted-expertの経路を追加したと説明する。ビルド記録、パッチ、設定、カーネル資料、測定スクリプト、品質確認資料をリポジトリに含むとしている。重みやパック、コンパイル済みライブラリはこのリポジトリには含まず、別のHugging Faceパッケージを配布先として案内している。

## 依存関係

- READMEが挙げる構成要素は、SM70対応の1CatAI/1Cat-vLLM fork、v100-skinny kernels、IQ expert op、DeepSeekの設定・tokenizer・DSpark drafter、およびNVFP4とGSQ-RCO GGUF由来の重み。READMEは、配布パッケージに構成ファイルや重みが含まれると説明している。各依存物の個別条件や第三者環境での互換性はここでは確認していない。

## 実行条件

- README記載の構成対象は、V100-SXM2 32 GBを8枚搭載した環境で、2枚のNVLinkボードに各4枚を配置する構成。各段のカード順、電力・クロック制限など測定条件はREADMEが案内する測定記録に記載されるとしている。第三者環境での実行・再現は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- このREADMEだけでは、インストールからサーバー起動までの完全なコマンド列は確認できない。READMEはlauncher、serving templates、tier mapsの所在と、重みを含む別パッケージを案内している。

## 変更履歴

- 2026-12-13: 初回登録
