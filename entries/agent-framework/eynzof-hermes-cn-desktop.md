---
name: "Hermes Agent CN Desktop"
genre: "agent-framework"
url: "https://github.com/Eynzof/Hermes-CN-Desktop"
flags: ["unverified"]
risk_notes: "README冒頭ではWindows・macOSをネイティブ対応と説明。Linuxはビルド・配布手順の記載に限られる。READMEのライセンスバッジはPolyForm NC 1.0.0だが、GitHub APIのライセンス識別値はunknown。隔離機能の詳細は添付READMEでは確認できない。 GitHub APIでライセンスを確認できていません。"
repo: "Eynzof/Hermes-CN-Desktop"
stars: 1846
forks: 110
open_issues: 155
size_kb: 65609
language: "TypeScript"
created: "2026-05-21"
updated: "2026-12-21"
archived: false
license: "unknown"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/GitTrend0x/status/2134499119955648857"]
fetched_at: "2026-12-21T10:20:58.550467+00:00"
---

# Hermes Agent CN Desktop

## 出来ること

- READMEによると、Hermes Agentのチャット、ストリーミング出力、添付、MCP、Skills、Memory、定期タスクをデスクトップ画面から操作できる。ローカル内核のインストール、更新、健康診断、ロールバックを提供する。

## 目的・背景

- 既存のDashboardを補完するデスクトップ用シェル。ネイティブウィンドウ、ローカルプロセス管理、ファイル選択、ランタイム管理を担当する。Agent runtimeとDashboardのソースはHermes-CN-Coreにある。

## 依存関係

- 開発にはRust stable、Node.js 20以上、pnpm 9以上を使用する。ローカルDashboard開発にはHermes-CN-Coreまたはインストール済みHermes CLIが必要。macOSではXcode Command Line Toolsも必要。

## 実行条件

- README記載のv1.0.4ではWindows x64、macOS Apple Silicon・Intelのインストーラーを案内。インストール後にAPIキーまたはローカルモデルのエンドポイントを設定する。Linux x64向けには.debと.AppImageのビルド手順がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 配布ページからOSに合うインストーラーを取得してインストールし、モデルサービスのAPIキーまたはローカルエンドポイントを設定する。開発時は `pnpm install`、別ターミナルで `hermes dashboard --host 127.0.0.1 --port 9120 --no-open` を実行し、`pnpm tauri:dev` で起動する。

## 変更履歴

- 2026-12-22: 初回登録
