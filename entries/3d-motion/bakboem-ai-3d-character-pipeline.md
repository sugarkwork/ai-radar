---
name: "charpipe (AI 3D Character & Animation Pipeline)"
genre: "3d-motion"
url: "https://github.com/bakboem/ai-3d-character-pipeline"
repo: "bakboem/ai-3d-character-pipeline"
license: "MIT"
language: "Python"
stars: 178
forks: 34
open_issues: 0
size_kb: 17220
created: "2026-11-30"
updated: "2026-12-21"
archived: false
commits_30d: 8
commits_90d: 8
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/flxrnc/status/2135027601240478079"]
fetched_at: "2026-12-22T06:30:13.473719+00:00"
---

# charpipe (AI 3D Character & Animation Pipeline)

## 出来ること

- READMEでは、4方向のコンセプト画像を入力し、Tripo Studio MCPで3Dモデルと自動リグを作成、Blenderで調整してGLBを書き出し、Mixamoのアニメーションを適用するキャラクターパイプラインとして説明されています。作者は、19種類のモーション修復CLIツールも含むとしています。これらの機能・所要時間・出力品質に関する説明はREADME記載の作者の主張です。

## 目的・背景

- READMEによると、全身衣装込みのキャラクターを生成してモデル全体を差し替える方式を採り、モジュラー装備で発生するウェイト転送や装備の貫通調整の負担を減らすことを狙っています。効果や制作実績は作者の説明であり、独立した実測としては確認していません。

## 依存関係

- READMEのQuickstartではNode.js、Python、Blender、Codex CLI、Claude Tripo MCP、basisuの準備確認を案内しています。実際の生成工程ではTripo Studio MCPの接続が必要です。ローカル環境のdry-runは付属のサンプルキャラクターを使い、Tripoクレジットなしで実行する手順として説明されています。

## 実行条件

- READMEはNode.js 22.6以上、Blender 4.xまたは5.xを示し、macOS・Windows・Linuxに対応すると記載しています。Tripo Studio MCPの接続URLは https://msapi.tripo3d.ai/mcp です。README記載の概算では実生成に約130 Tripo creditsを要します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のdry-run手順は、リポジトリをcloneして `npm install`、`npm run doctor`、`npm run demo` の順に実行し、必要なら `npm run ui` でローカルUIを起動する流れです。実際に生成する場合はTripo Studio MCPを設定して認証し、例として `node bin/charpipe.mjs tripo mcp --runner auto --name sample_ranger --input-dir examples/sample-character --out-dir workspace/tripo/sample_ranger --yes` を実行します。READMEは各ステージが既定でdry-runで、生成を進めるには `--yes` が必要と説明しています。

## 変更履歴

- 2026-12-22: 初回登録
