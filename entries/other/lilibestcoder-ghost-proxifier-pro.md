---
name: "Ghost Proxifier Pro"
genre: "other"
url: "https://github.com/liliBestCoder/ghost-proxifier-pro"
repo: "liliBestCoder/ghost-proxifier-pro"
license: "unknown"
stars: 709
language: "HTML"
created: "2026-03-17"
updated: "2026-12-23"
forks: 38
open_issues: 2
commits_30d: 18
commit_cadence: "weekly"
commits_90d: 41
size_kb: 14988
archived: false
flags: ["low-quality", "unverified"]
risk_notes: "READMEに、未署名インストーラーについてEdgeのダウンロード保護を一時停止し、SmartScreenの警告を越えて実行する手順があります。出所の確認を促す記載もありますが、保護機能を迂回する案内には注意が必要です。 READMEは未署名インストーラーのダウンロードや実行でEdgeの保護機能・SmartScreenを一時的に迂回する手順を案内しています。実行ファイルの安全性や記載された機能の実用性は独立確認していません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/fhwofjow51260/status/2135735426044641362"]
fetched_at: "2026-12-24T02:52:35.854843+00:00"
---

# Ghost Proxifier Pro

## 出来ること

- 公式READMEは、Windows上で対象プロセスと子プロセスの通信をHTTPまたはSOCKS5プロキシへ転送し、TCPとUDPを扱うツールと説明しています。アプリごとのプロキシ設定や、Chromeの複数インスタンスに異なる上流ノードを割り当てるプラグインも紹介されています。これらはREADMEに記載された機能説明で、独立した動作確認ではありません。

## 目的・背景

- システムプロキシに従わないアプリや、複数のVPN・プロキシ環境で、対象アプリごとに通信経路を設定する用途をREADMEが挙げています。

## 依存関係

- READMEは仮想ネットワークアダプターやカーネルドライバーのインストールを不要と説明しています。その他の依存関係はREADME内の提示情報から確認できません。

## 実行条件

- READMEの対象はWindowsです。インジェクション前に対象アプリと子プロセスを完全終了し、ショートカットまたは.exeをウィンドウへドラッグするよう案内されています。署名証明書未購入との説明があり、Windowsの保護機能が警告を出す場合の回避手順も記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内では、対象アプリとその子プロセスを完全終了し、アプリのショートカットまたは.exeをGhost Proxifier Proのウィンドウへドラッグします。その後、対象アプリにHTTPまたはSOCKS5プロキシを設定します。実用性や再現性は独立確認していません。

## 変更履歴

- 2026-12-24: 初回登録
