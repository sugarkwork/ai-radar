---
name: "moe-offload-bench"
genre: "eval"
url: "https://github.com/willeyh-git/moe-offload-bench"
repo: "willeyh-git/moe-offload-bench"
license: "unknown"
stars: 2
language: "Python"
created: "2026-11-11"
updated: "2026-12-08"
forks: 0
open_issues: 0
commits_30d: 13
commit_cadence: "weekly"
commits_90d: 68
size_kb: 13453
archived: false
flags: ["unverified"]
risk_notes: "記載された性能値はREADME記載の単一環境・各モデルの実行条件に基づく作者報告で、独立実測ではない。READMEには誤ったsampling settingsで実行されたradianceのQwen4測定値が明記されており、適正設定のsweep値と直接比較できない。ライセンスは確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/ai_hakase_/status/2123613809659040061"]
fetched_at: "2026-12-25T09:49:18.715841+00:00"
---

# moe-offload-bench

## 出来ること

- READMEでは、Radeon 9070 XT上でllama.cpp、exllamav3、Polystrataなどを用い、MoEモデルのCPU expert offloadとhot expert cacheを調べています。モデル別の記録に設定、結果、所見、raw runsへの案内があります。ベンチマーク手順は、固定したprompt長でprefillを測り、各長さで512 tokenのdecodeを測定し、可能な場合は5回実行して中央値を報告するものです。

## 目的・背景

- GPUの16 GB VRAMに収まらないMoEモデルを128K以上のcontextで動かす場合の性能を、CPUへのexpert offloadによる影響を抑えながら比較することが目的です。READMEの目標値はprefill 1,500 tok/s超、decode 100 tok/s超ですが、これはプロジェクトの目標であり全測定の達成を意味しません。

## 依存関係

- READMEは計測に別リポジトリのllm-bench（Go、commit f5de163）を使用し、各エンジンのOpenAI互換サーバーを通じて測定すると説明しています。エンジンごとの設定資料へのリンクもあります。各エンジンの導入依存関係はこのREADMEだけでは確認できません。

## 実行条件

- READMEに記載された測定環境はCachyOS系Linux、AMD Ryzen 7 5700X3D、32 GB DDR4-3200、Gigabyte Radeon 9070 XT Gaming OC（電力上限300 W）です。結果はこの環境とモデル別設定に基づく作者の測定記録です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのベンチプロトコルに従う場合は、対象エンジンのOpenAI互換サーバーを起動し、llm-benchで4k、16k、32k、64k、96k、128kを目標にprefillを測定した後、各prefill長で512 tokenのdecodeを測定します。可能な場合は各サイズを5回実行し、中央値を記録します。READMEだけでは各エンジンの導入・起動コマンドまでは確認できません。

## 変更履歴

- 2026-12-25: 初回登録
