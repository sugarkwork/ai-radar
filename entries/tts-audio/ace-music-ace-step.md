---
name: "ACE-Step"
genre: "tts-audio"
url: "https://github.com/ACE-Music/ACE-Step"
repo: "ACE-Music/ACE-Step"
license: "Apache-2.0"
stars: 5252
language: "Python"
created: "2025-04-28"
updated: "2026-12-14"
forks: 691
open_issues: 158
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 14347
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2026-12-18"
first_seen: "2026-12-18"
sources: ["https://x.com/Y0urDumble/status/2133611052323541323"]
fetched_at: "2026-12-18T14:13:53.188098+00:00"
---

# ACE-Step

## 出来ること

- 公式READMEでは、テキストや歌詞からの音楽生成、複数ジャンル・楽器編成、歌唱表現、リミックスや歌詞編集などを機能として説明しています。作者による性能説明では、A100上で最大4分の音楽を20秒で生成するとしていますが、これはREADME記載の主張です。READMEは19言語を挙げ、上位10言語に日本語を含めています。

## 目的・背景

- 音楽生成の速度、楽曲構成の一貫性、制御性を両立するオープンソースの基盤モデルを目指すとREADMEで説明しています。

## 依存関係

- README抜粋から、必要な依存関係を特定できません。

## 実行条件

- READMEはA100 GPUでの生成速度を報告しています。一般的な実行環境の要件は、この資料から確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: READMEでは音楽生成の対応言語として日本語を列挙しています。（出典: https://github.com/ACE-Music/ACE-Step）

## 最短手順

- READMEに記載されたメモリ最適化の起動例は `acestep --torch_compile true --cpu_offload true --overlapped_decode true` です。Windowsでは `pip install triton-windows` の実行を案内しています。

## 変更履歴

- 2026-12-18: 初回登録
