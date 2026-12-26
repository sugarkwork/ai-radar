---
name: "AgentSCAD"
genre: "agent-framework"
url: "https://github.com/Kevoyuan/AgentSCAD"
repo: "Kevoyuan/AgentSCAD"
license: "MIT"
stars: 50
language: "TypeScript"
created: "2026-04-25"
updated: "2026-12-26"
forks: 7
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 45423
archived: false
flags: ["unverified"]
risk_notes: "CADGenBenchのスコアはREADME記載の作者側報告で、手動検証は未完了とされている。構造的に有効なSTEPであることは、寸法精度や製造可能性を保証しない。READMEの提示範囲では自動修復の具体的な手順は確認できない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/hsianghui/status/2132152175891742787"]
fetched_at: "2026-12-26T23:23:45.882759+00:00"
---

# AgentSCAD

## 出来ること

- 自然言語または寸法入りPNG/JPEG/WebP図面から、編集可能なOpenSCAD、STLメッシュ、STEPソリッド、PNGプレビューを生成する。既存STEPの一部編集、形状検証、アセンブリ検証にも対応するとREADMEに記載。ブラウザーのワークスペース、CLI、MCPサーバー、TypeScript SDKを提供する。

## 目的・背景

- CADの設計・検証・反復を行うオープンソースエージェントとして説明されている。ベンチマーク数値はREADME掲載の作者側報告であり、手動検証は保留中。

## 依存関係

- ブラウザーワークスペースのクイックスタートはNode.js 22.22以上、OpenSCAD、モデルプロバイダーを要件としている。CLIはPython 3、uv、Bun、OpenSCADを要件としている。

## 実行条件

- READMEには、リポジトリをcloneし、依存関係を導入して.envを設定した後、DBを準備してnpm run devでローカルワークスペースを起動する手順がある。CLIではインストーラー実行後、agentscad rebuildにSCADファイル、寸法値、出力先を指定して再構築する例がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- CLI例では、agentscad rebuild examples/verify/two-part-hinge/pin.scad --set length_mm=16 --out pin-build を実行し、agentscad inspectで再構築前後のSTLを確認する。READMEの例では寸法が12 mmから16 mmへ変わり、再構築したソース、メッシュ、プレビューが出力される。

## 変更履歴

- 2026-12-26: 初回登録
