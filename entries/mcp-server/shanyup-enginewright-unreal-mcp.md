---
name: "Enginewright"
genre: "mcp-server"
url: "https://github.com/shanyup/enginewright-unreal-mcp"
repo: "shanyup/enginewright-unreal-mcp"
license: "MIT"
stars: 13
language: "C++"
created: "2026-11-07"
updated: "2026-11-21"
forks: 0
open_issues: 12
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 8
size_kb: 6852
archived: false
flags: ["unverified"]
risk_notes: "READMEではv0.5をearly previewとし、APIが1.0前に変更される可能性があると説明している。記載された機能・検証結果はREADME上の作者の説明であり、独立した動作確認ではない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2132090662204108933"]
fetched_at: "2026-12-27T00:48:54.525633+00:00"
---

# Enginewright

## 出来ること

- READMEによると、Unreal Engine Editor内でMCPサーバーを動かし、MCPクライアントからプロジェクトの読み書き、Play In Editorでの実行、画面上の状態確認を行える。ウィジェットの描画確認、実行中にプレイヤーが操作できるUIの確認、画面上の入力ヒントと実際の入力バインディングの照合などを説明している。

## 目的・背景

- READMEでは、変更内容を検証し、書き込み後に読み戻して比較することを設計方針としている。v0.5はearly previewで、メンテナーは1人、APIは1.0前に変更される可能性があると記載されている。

## 依存関係

- READMEではネイティブC++エディタープラグインとして説明され、Python、Node、プロキシプロセスは不要としている。エージェント接続にはMCPクライアントが必要。

## 実行条件

- READMEでテスト済みとされるのはUnreal Engine 5.8のWindows（Win64）。他のUnreal Engineバージョン、macOS、Linuxは未テストと記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順では、UE 5.8 Win64向けリリースzipをプロジェクトのPlugins/Enginewrightに展開してプロジェクトを開き、Saved/Enginewright/clientsに生成されるクライアント設定をMCPクライアントへ登録する。接続後、エージェントにdoctorを実行させて状態を確認し、widget_renderを使ってウィジェットを描画する例が示されている。

## 変更履歴

- 2026-12-27: 初回登録
