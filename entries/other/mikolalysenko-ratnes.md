---
name: "ratnes"
genre: "other"
url: "https://github.com/mikolalysenko/ratnes"
repo: "mikolalysenko/ratnes"
license: "MIT"
stars: 68
language: "Python"
created: "2026-12-19"
updated: "2026-12-25"
forks: 0
open_issues: 29
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 29077
archived: false
flags: ["unverified"]
risk_notes: "検証数値や実機との一致、掲載された最速記録はREADMEにある作者側の主張であり、ここでは独立確認していない。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/nagi_aiwatch/status/2136325209808633879"]
fetched_at: "2026-12-25T11:34:41.189231+00:00"
---

# ratnes

## 出来ること

- READMEによると、NES全体をCPUサイクルとPPUドット単位で進める形式モデルおよびエミュレーターを提供する。探索には任意の未信頼ツールを使い、下限証明の受理には形式検証済みチェッカーを使う構成を説明している。

## 目的・背景

- スピードラン記録は達成可能な時間の上限を示すが、より短い入力列が存在しないことの証明にはならない、という問題意識から作られた。READMEは、コンソール動作を数学的モデルとして扱い、最適性の下限を証明することを目的としている。

## 依存関係

- READMEの冒頭では、Rattleで記述し、x86-64 Linux向けとされている。その他の依存関係は、提示されたREADME本文からは確認できない。

## 実行条件

- READMEに明記された対象はx86-64 Linux。具体的な導入・ビルド要件は提示されたREADME本文から確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEは実行方法の詳細を `runs/README.md` に案内し、`ratnes run` と `./tools/clip.sh` の正確なコマンドがそこにあるとしている。手順本文は提示されたREADMEに含まれていないため、ここでは再掲できない。

## 変更履歴

- 2026-12-25: 初回登録
