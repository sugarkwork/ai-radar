---
name: "PerfectFit — Filament Calibration Wizard"
genre: "other"
url: "https://github.com/Django1982/Filament_Calibration_Wizard"
repo: "Django1982/Filament_Calibration_Wizard"
license: "AGPL-3.0"
stars: 153
language: "TypeScript"
created: "2026-07-18"
updated: "2026-12-26"
forks: 6
open_issues: 7
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 50
size_kb: 3690
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/Ryrenz/status/2130635839042453881"]
fetched_at: "2026-12-28T12:59:47.224990+00:00"
---

# PerfectFit — Filament Calibration Wizard

## 出来ること

- Orca Slicer（既定）またはBambu Studio向けのフィラメントプロファイル調整を、温度、フロー比の2段階調整、pressure advance、リトラクション、最大体積速度、最終確認プリントの順に案内する。Coach ModeとExpert Modeがあり、計算の入力値・式・代入・丸めを表示するとREADMEに記載されている。

## 目的・背景

- READMEでは、チュートリアルや表計算に頼らず、ガイド付きの手順でフィラメントプロファイルを調整するローカル優先のWebアプリとして説明されている。

## 依存関係

- 開発・ビルドにはNode.js 20.19+または22.12+が必要。任意のセルフホストサーバーはNode 24を対象とし、READMEではNode標準のhttpとnode:sqliteを使い追加npm依存なしと説明されている。

## 実行条件

- ビルド成果物は静的ファイルとして配信できる。READMEにはNginxまたはApacheでの配信方法、HTTP(S)で初回ロード後にオフライン利用できるPWAの説明がある。Docker利用時はリポジトリからイメージをビルドする手順が記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 開発実行はリポジトリを取得後、`npm install`、`npm run dev`。プリンターデータベースを更新する場合は、READMEに記載のExcelブックの「Printer Specifications」シートを編集し、`npm run generate:printers`を実行する。

## 変更履歴

- 2026-12-28: 初回登録
