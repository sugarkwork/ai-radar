---
name: "SPL Open Data"
genre: "other"
url: "https://github.com/Sport-Performance-Lab/SPL-Open-Data"
repo: "Sport-Performance-Lab/SPL-Open-Data"
license: "unknown"
stars: 100
language: "Jupyter Notebook"
created: "2024-08-22"
updated: "2026-11-10"
forks: 30
open_issues: 2
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 615220
archived: false
flags: ["unverified"]
risk_notes: "READMEはライセンスをCC BY-NC-SA 4.0と記載する一方、取得済みGitHub API情報ではlicenseがunknown。適用条件はLICENSEで確認が必要。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/tokufxug/status/2120329908534890497"]
fetched_at: "2026-11-30T22:18:56.651883+00:00"
---

# SPL Open Data

## 出来ること

- スポーツのマーカーレス・モーションキャプチャデータを閲覧・分析用に取得できる。READMEのデータ概要には、バスケットボールのフリースロー（参加者5人、試行583件、セッション2件）とホッケーのゴールキーパーセーブ（参加者1人、試行81件、セッション1件）が掲載されている。

## 目的・背景

- MLSE Sport Performance Labが収集した生の動作データを公開し、スポーツバイオメカニクスのデータへのアクセスと分析スキルの向上を支援することが目的とREADMEに記載されている。参加者は非プロ選手で、動作データ公開について説明を受け同意したとREADMEは述べている。

## 依存関係

- READMEに記載なし。

## 実行条件

- データ取得にはGitが必要。README記載のコマンドは `git clone https://github.com/mlsedigital/SPL-Open-Data.git`。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のcloneコマンドで取得する。データは `[sport]/[action_type]/participant_information.json` と、参加者ごとの `trial_data/[trial_id].json` からなる構成。各アクションのREADMEに関連ドキュメントがあると説明されている。

## 変更履歴

- 2026-12-04: 初回登録
