---
name: "Window Sweaters"
genre: "other"
url: "https://github.com/saragordic/window-sweaters"
repo: "saragordic/window-sweaters"
license: "GPL-3.0"
stars: 1653
language: "C"
created: "2026-09-15"
updated: "2026-11-13"
forks: 51
open_issues: 15
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 12
size_kb: 56004
archived: false
flags: ["unverified"]
risk_notes: "作者によるとmacOS 13以降のApple SiliconおよびIntel向け。macOS 26のApple Siliconでテストした一方、古いmacOSとIntel Macでは同程度の実機テストをしていない。macOSの非公開ウィンドウAPIを利用するため、OS更新が動作に影響する可能性がある。"
type: "repo"
added: "2026-12-17"
first_seen: "2026-12-17"
sources: ["https://x.com/Ryrenz/status/2121785762647613801"]
fetched_at: "2026-12-17T02:45:15.630312+00:00"
---

# Window Sweaters

## 出来ること

- ウィンドウに編み目風の枠を表示し、メニューバーからスタイル、模様、枠幅、編み目サイズを調整できます。アプリ単位で適用を外したり、全アプリで無効にしてから選択したアプリだけに適用したりできます。READMEでは、37アプリ向けの手作業で選んだ配色と、ほかのアプリのアイコン色を使う模様を説明しています。

## 目的・背景

- 作者は、デスクトップ上で多数のウィンドウを見分けやすくし、見た目を好みに合わせる目的で作ったと説明しています。

## 依存関係

- 作者のビルド手順ではApple Command Line ToolsとPython 3が必要です。

## 実行条件

- README記載の対象はmacOS 13以降、Apple SiliconおよびIntelです。アクセシビリティアクセスを求められた場合は、システム設定からWindow Sweatersに許可を与える手順が示されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Homebrewで導入する場合は `brew trust saragordic/tap`、続けて `brew install --cask saragordic/tap/window-sweaters` を実行し、Applicationsフォルダから開きます。macOSにブロックされた場合、起動を試した後に「システム設定 → プライバシーとセキュリティ → このまま開く」から許可する手順がREADMEにあります。

## 変更履歴

- 2026-12-17: 初回登録
