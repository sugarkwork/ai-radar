---
name: "Aletheia"
genre: "coding-agent"
url: "https://github.com/firatmio/aletheia"
repo: "firatmio/aletheia"
license: "Apache-2.0"
stars: 20
language: "Go"
created: "2026-10-21"
updated: "2026-10-25"
forks: 0
open_issues: 2
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 100
size_kb: 965
archived: false
flags: ["unverified"]
risk_notes: "READMEの性能数値は作者が記載した実験結果で、独立検証は確認していません。実験条件や限界はREADME内のdocs/dogfood-4.2.mdを参照してください。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/RealMarvelX/status/2122254503424504097"]
fetched_at: "2026-12-21T19:56:31.987166+00:00"
---

# Aletheia

## 出来ること

- コーディングエージェントのメモリにコード上の根拠を紐付け、呼び出すたびに根拠を確認します。根拠が壊れたメモリはエージェントに表示せず、移動したGo宣言は新しい場所を示すとREADMEは説明しています。セッション終了時に変更ファイルを記録し、次の同種タスクの開始位置に使う機能も記載されています。

## 目的・背景

- READMEは、セッションをまたいでエージェントが情報を忘れる問題と、古くなった記憶が類似度だけで関連情報として扱われる問題を挙げています。根拠が現在も有効か確認できるメモリを提供する目的だと説明しています。

## 依存関係

- READMEのバッジには依存関係0とあります。接続方法によってはNode.jsまたはGoが必要です。

## 実行条件

- README記載では、npm経由はNode.js 18以上で任意のOS、Go install経由はGo 1.24以上です。配布アーカイブはLinux、macOS、Windows向けとされています。Claude Codeではプラグインまたは手動フック、MCP対応エージェントではMCP接続を案内しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのClaude Codeプラグイン手順は、`/plugin marketplace add firatmio/aletheia`、`/plugin install aletheia@aletheia`、`/aletheia:setup`です。手動設定の場合は、プロジェクト内で `aletheia init --agents --claude-hooks` を実行し、`aletheia hook --dry-run` で出力を確認する例が掲載されています。一般的な導入方法として `npm install -g @firatmio/aletheia`、`go install github.com/firatmio/aletheia/cmd/aletheia@latest` も記載されています。

## 変更履歴

- 2026-12-22: 初回登録
