---
name: "PI Dashboard"
genre: "coding-agent"
url: "https://github.com/BlackBeltTechnology/pi-agent-dashboard"
flags: ["unverified"]
risk_notes: "READMEによると、macOS配布物は未notarizedで、Windowsでは初回起動時にSmartScreen警告が表示されます。記載された機能や導入手順の実機での再現性は未確認です。"
repo: "BlackBeltTechnology/pi-agent-dashboard"
stars: 371
forks: 59
open_issues: 36
size_kb: 322755
language: "TypeScript"
created: "2026-03-23"
updated: "2026-12-26"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/GitTrend0x/status/2132370351682179426"]
fetched_at: "2026-12-26T22:07:54.282272+00:00"
---

# PI Dashboard

## 出来ること

- Piの複数セッションをブラウザーの1画面で起動・管理し、推論過程をリアルタイムに表示するダッシュボード。READMEはノートPCまたはスマートフォンから操作できると説明しています。OpenSpecの変更をセッションに添付する機能も案内されています。機能説明はREADMEの記載で、独立した動作確認はありません。

## 目的・背景

- Piエージェントの並列セッションをまとめて扱い、作業状況をブラウザーから確認・操作するためのツールとしてREADMEで紹介されています。Oh My Piは非対応と明記されています。

## 依存関係

- npm経由の利用では、READMEにNode.js要件として26.0.0以上27未満の記載があります。Electron版はNode.jsやnpmを必要としないスタンドアロンモードを案内しています。

## 実行条件

- 導入方法はElectronデスクトップアプリ、npmパッケージ、ソースからの導入の3種類です。READMEはmacOS（Apple Silicon / Intel）、Linux（x64 / ARM64）、Windows（x64 / ARM64）の配布形式を記載しています。macOS版は13以降が必要とされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- CLI利用者向けのREADME記載手順は、`npm install -g @blackbelt-technology/pi-agent-dashboard` の後に `pi-dashboard` を実行し、表示されたローカルURLをブラウザーで開く方法です。既にPiを導入済みの場合は `pi install npm:@blackbelt-technology/pi-agent-dashboard` を使う手順も案内されています。

## 変更履歴

- 2026-12-26: 初回登録
