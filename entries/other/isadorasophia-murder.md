---
name: "Murder Engine"
genre: "other"
url: "https://github.com/isadorasophia/murder"
repo: "isadorasophia/murder"
license: "MIT"
stars: 3354
language: "C#"
created: "2022-10-23"
updated: "2026-11-22"
forks: 97
open_issues: 16
commits_30d: 35
commit_cadence: "daily"
commits_90d: 100
size_kb: 19074
archived: false
flags: ["unverified"]
risk_notes: "開発中のエンジンで大きな変更や破壊的変更が予想されるとREADMEに記載。コンソール対応は進行中で、Web・モバイルの公式サポート予定はないとされる。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/dextune/status/2119490131677880811"]
fetched_at: "2026-11-22T14:08:46.827448+00:00"
---

# Murder Engine

> 出典の確認日時: 2026-11-22 14:08 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- FNAベースのピクセルアート向けECSゲームエンジン。Linux、macOS、Windows向けのゲームを対象にでき、Steam DeckもLinuxに含むとREADMEは説明しています。

## 目的・背景

- エディターをゲーム本体と別プロジェクトに置き、ゲーム側のコードにエディターのコードが触れない構成を採用しています。外部のエディター実行ファイルに依存せず、プロジェクト側で制御する設計です。

## 依存関係

- READMEによると、エンジンはFNA上に構築され、ECSのフレームワークとしてBangを使用します。NuGetパッケージはまだなく、git submoduleで参照する方法が推奨されています。

## 実行条件

- 開発時にエディターを実行する環境としてLinux、macOS、Windows、Steam Deckをサポートし、必要なものは.NET 8 SDKとREADMEに記載されています。ゲームの対象プラットフォームはLinux、macOS、Windowsです。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEが推奨する方法は、git submoduleでMurderを参照し、.csprojから利用することです。構成やワールド、エンティティ、コンポーネントの例を知るには、READMEが案内するHello Worldプロジェクトまたはgame jamプロジェクトを参照してください。

## 変更履歴

- 2026-12-05: 初回登録
