---
name: "pi-fusion"
genre: "agent-framework"
url: "https://github.com/synthetic-recon/pi-fusion"
repo: "synthetic-recon/pi-fusion"
license: "MIT"
stars: 59
language: "TypeScript"
created: "2026-06-14"
updated: "2026-12-22"
forks: 11
open_issues: 2
commits_30d: 21
commit_cadence: "daily"
commits_90d: 26
size_kb: 2283
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・実行条件。"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/GitTrend0x/status/2137443520239616190"]
fetched_at: "2026-12-29T01:59:52.679593+00:00"
---

# pi-fusion

## 出来ること

- Piで認証済みの複数モデルに質問を並列送信し、judgeモデルが回答間の合意点、矛盾、部分的な網羅、独自の洞察、見落としを整理。その分析を受けてアクティブモデルが最終回答を作る。README記載の機能説明であり、回答品質の独立評価は未実施。

## 目的・背景

- 設計上のトレードオフ、コードレビュー、調査など、単一モデルの回答だけでは不安な問いに複数の視点を加える目的。READMEでは、通常の質問は自動判定で必要な場合にだけfusionを使う設定が既定と説明されている。

## 依存関係

- Piの拡張として動作。Node.js 22.19.0以上、Pi 1.0.0以上が必要。

## 実行条件

- Piで `pi install npm:pi-fusion` を実行して導入する。既存セッションでは `/reload` が必要。モデルはPiで利用可能な認証済みプロバイダーから選択される。READMEは追加アカウントや設定なしで開始できると説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pi install npm:pi-fusion` を実行する。2. 既存セッションなら `/reload` する。3. 通常の依頼文で自動判定に任せるか、`/fusion 質問文` で単発実行する。モデルやjudgeを選ぶ場合は `/fusion-setup` を使う。

## 変更履歴

- 2026-12-29: 初回登録
