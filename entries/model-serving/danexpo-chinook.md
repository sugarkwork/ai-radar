---
name: "Chinook"
genre: "model-serving"
url: "https://github.com/danexpo/chinook"
repo: "danexpo/chinook"
license: "MIT"
stars: 9
language: "C++"
created: "2026-12-05"
updated: "2026-12-07"
forks: 4
open_issues: 2
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 30839
archived: false
flags: ["unverified"]
risk_notes: "投稿はv0.2.0の性能を主張していますが、添付READMEはv0.3.0を示しており、対象版が異なります。性能値はREADMEに記載された作者の測定報告で、独立検証していません。"
type: "repo"
added: "2026-12-07"
first_seen: "2026-12-07"
sources: ["https://x.com/danexpo/status/2129649945871618244"]
fetched_at: "2026-12-07T07:37:56.005682+00:00"
---

# Chinook

## 出来ること

- READMEは、標準GGUFモデル向けのllama-server代替として、OpenAIおよびAnthropic API、Jinjaツール呼び出し、複数スロットサービングを挙げています。Qwen、Gemma、Inkling、GLM、Lingなどの対応モデルと、CUDA sm_70、ROCm HIP gfx1030を記載しています。Tesla V100とRX 6900 XTでの性能値は作者報告です。

## 目的・背景

- READMEによると、ChinookはTesla V100やRX 6900 XTなどのGPUで、疎なMoEやハイブリッド注意機構を持つモデルの推論を高速化することを目的としています。

## 依存関係

- READMEにはNVIDIA CUDAビルド（sm_70）およびAMD ROCm HIPビルド（gfx1030）が記載されています。個別の依存パッケージ一覧は、提示されたREADME部分からは確認できません。

## 実行条件

- README記載の対象はNVIDIA Tesla V100（CUDA sm_70）とAMD Radeon RX 6900 XT（ROCm HIP gfx1030）です。Tesla P40（sm_61）はexperimentalとされています。掲載された性能表には2枚構成での測定条件もあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 提示されたREADME部分にはQuick Startへのリンクがありますが、手順本文は含まれていないため、ここでは具体的なビルド・起動手順を確認できません。

## 変更履歴

- 2026-12-07: 初回登録
