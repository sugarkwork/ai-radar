---
name: "Bambuddy"
genre: "other"
url: "https://github.com/maziggy/bambuddy"
repo: "maziggy/bambuddy"
license: "AGPL-3.0"
stars: 3585
language: "Python"
created: "2025-11-28"
updated: "2026-12-21"
forks: 594
open_issues: 295
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 1274457
archived: false
flags: ["unverified"]
risk_notes: "機能説明は公式READMEの記載に基づき、独立した実機検証は行っていない。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/hsianghui/status/2134791089190256760"]
fetched_at: "2026-12-21T05:52:10.541290+00:00"
---

# Bambuddy

## 出来ること

- Bambu Labプリンター向けのセルフホスト型コマンドセンター。READMEはファイル管理、印刷キュー、カメラ、統合スライスなどを主要機能として紹介している。H2/P2Sシリーズでは、Bambu Studioの「Print」操作で送信したスライスデータをBambuddyが読み取れず、アーカイブに名前と時刻のみが記録される場合があるとしている。回避策として、Bambuddyから印刷を開始するかOrcaSlicerでスライスする方法、またはBambu Studioの「Send」で「External」を選んでから印刷を開始する方法を案内。プリンター内のカードまたはUSBメモリが必要との記載がある。

## 目的・背景

- Bambu Labプリンターをベンダーのクラウドに依存せず、自前で管理するためのダッシュボードとしてREADMEで説明されている。

## 依存関係

- READMEの提示部分では依存関係を確認できない。

## 実行条件

- セルフホスト型。READMEの提示部分では具体的なOS、実行環境、依存関係の条件を確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のH2/P2Sアーカイブ制限を避ける場合は、Bambuddyから印刷を開始するか、OrcaSlicerでスライスする。Bambu Studioを使う場合は「Print」ではなく「Send」を選び、「External」を指定して送信後に印刷を開始する。いずれもプリンターにカードまたはUSBメモリが必要とされる。

## 変更履歴

- 2026-12-21: 初回登録
