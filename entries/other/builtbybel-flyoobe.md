---
name: "Flyoobe"
genre: "other"
url: "https://github.com/builtbybel/Flyoobe"
repo: "builtbybel/Flyoobe"
license: "MIT"
stars: 7398
language: "C#"
created: "2024-10-19"
updated: "2026-10-08"
forks: 395
open_issues: 131
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 7474
archived: false
flags: ["unverified"]
risk_notes: "Flyoobe 3のリリースは進行中だが、リファクタ後の3.xソースは公開準備中。リポジトリに現在見えるソースは旧世代で、Flyoobe 3のソース仕様を示すものではない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/0xGky/status/2131621317170565584"]
fetched_at: "2026-12-27T13:15:43.683180+00:00"
---

# Flyoobe

## 出来ること

- READMEはFlyoobe 3について、Windowsのセットアップ、推奨事項の確認、アカウント・ネットワーク・ブラウザー・アプリ・個人設定・Windows Updateの設定、プリインストールアプリの確認後の削除、再利用できるレシピの書き出し、任意のSetup Actionsによる拡張、Windowsのアップグレード経路を案内すると説明している。これらはREADMEに記載された機能説明で、独立した動作確認ではない。

## 目的・背景

- Flyby11として、Windows 11のハードウェア要件でインストールを止められるPC向けの小さなツールから始まり、Windowsセットアップ時の選択や繰り返し可能な構成を扱うFlyoobeへ発展したとREADMEは説明している。Flyby11 Classicは旧版で、現在は積極的に保守されていない。

## 依存関係

- READMEによると、任意のSetup ActionsはPowerShellベースで、Actionsアセットを展開して使う。Flyoobe 3本体の依存関係は提示されたREADME本文から確認できない。

## 実行条件

- READMEにはFlyoobe 3がWindowsセットアップ向けのアプリとあるが、対応Windows版や具体的な実行環境要件は本文に記載されていない。Setup Actionsは任意で既定では無効。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Setup Actionsを使う場合、公式リリースページからActionsアセットを取得して展開し、`Actions`フォルダーをFlyoobeの`Data`フォルダーへ置く（例：`Data\Actions\<action-id>\action.ini`）。Flyoobeの **Settings > Advanced** で **Setup Actions** を有効にする。READMEは、実行前にアクションの内容を確認するよう案内している。

## 変更履歴

- 2026-12-27: 初回登録
