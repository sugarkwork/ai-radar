---
name: "LatentLab"
genre: "eval"
url: "https://github.com/WayneJin0918/LatentLab"
repo: "WayneJin0918/LatentLab"
flags: ["unverified"]
risk_notes: "投稿の比較値はREADMEの最新記載と一致しない。投稿はJAM-Small 68.6%を比較の中心にしているが、READMEの2026-12-26更新ではWAEが79.5%と記載されている。いずれの性能値も独立実測としては確認していない。READMEが述べる「<3 ms」の計画器性能も未検証。"
stars: 52
forks: 5
open_issues: 1
size_kb: 161887
language: "Python"
created: "2026-12-18"
updated: "2026-12-26"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/KOF97AI/status/2136631768078012525"]
fetched_at: "2026-12-26T15:29:43.173733+00:00"
---

# LatentLab

## 出来ること

- READMEによると、JEPAの研究用ベンチマークとツールボックスを提供する。Roboトラックには10個の3D MuJoCo SFTタスクがあり、README記載時点でTrack 1は公開、Track 2は進行中。CUAとGamingはP0 Open TODOとされている。

## 目的・背景

- READMEは、JEPAの潜在空間での予測における定数崩壊や背景ノイズの影響を調べ、事前学習からSFT、RLまでの手法を比較することを目的として説明している。これらはプロジェクトの説明であり、効果を独立に確認したものではない。

## 依存関係

- 添付READMEでは、依存関係の一覧を確認できなかった。

## 実行条件

- 添付READMEでは、必要なOS、GPU、Python版などの実行条件を確認できなかった。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEはCLI例として `latentbench --leaderboard --track robo | cua | gaming | all` を示している。スコア提出には、指定された3 seedの実行ログとタスク・seedごとのJSONが必要と説明されている。

## 変更履歴

- 2026-12-26: 初回登録
