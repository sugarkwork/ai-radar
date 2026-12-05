---
name: "Aurelio"
genre: "finance-quant"
url: "https://github.com/LosaLosSantos/aurelio-finance"
repo: "LosaLosSantos/aurelio-finance"
license: "MIT"
stars: 353
language: "Python"
created: "2026-10-06"
updated: "2026-10-30"
forks: 99
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 100
size_kb: 9595
archived: false
flags: ["unverified"]
risk_notes: "AIの既定モデル、料金例、AI機能の利用にはREADME記載のOpenRouter設定が関係する。料金例は2026年10月のテストデータでの作者記載値で、将来の料金や実利用時の費用を保証するものではない。日本語対応はREADMEで確認できない。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/foodloss_otoko/status/2124556410143019415"]
fetched_at: "2026-11-23T12:22:52.053584+00:00"
---

# Aurelio

> 出典の確認日時: 2026-11-23 12:22 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- READMEによると、銀行・証券口座、現金、保有資産、資産配分、ファンドの国・セクター・企業・通貨別内訳、定期投資・不動産・負債、収入・支出・貯蓄率・目標を管理できる。任意のAIチャットは記録に基づく回答やウェブ検索を行い、変更案を確認カードとして提示すると説明されている。

## 目的・背景

- 資産や家計の記録を自分のコンピューターに置いて管理するための、資産管理・ファイナンシャルプランニングアプリ。AI機能は任意。

## 依存関係

- デモ起動の前提としてGit、Node.js 22以降、uvがREADMEに記載されている。AI機能を使う場合はOpenRouterのアカウント、クレジット、APIキーを用意し、backend/.envにOPENROUTER_API_KEYを設定する。

## 実行条件

- macOS/Linuxでは ./start.sh、WindowsではPowerShellから ./start.ps1 を実行する。READMEは初回起動時に必要なものをフォルダー内へインストールすると説明している。--demo（Windowsは -Demo）で架空データを使って試せる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Git、Node.js 22以降、uvを用意し、リポジトリを取得して ./start.sh --demo（Windowsは ./start.ps1 -Demo）を実行する。自身のデータで起動する場合はデモフラグを付けずに起動する。

## 変更履歴

- 2026-12-05: 初回登録
