---
name: "Vibe3D"
genre: "mcp-server"
url: "https://github.com/kevinpbuckley/Vibe3D"
repo: "kevinpbuckley/Vibe3D"
license: "MIT"
stars: 70
language: "C++"
created: "2026-08-29"
updated: "2026-12-14"
forks: 11
open_issues: 3
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 7
size_kb: 290
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された機能・手順・テスト方法は独立に実行確認していない。実用性と再現性は未確認。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/CY160909/status/2123938946044588208"]
fetched_at: "2026-12-26T05:51:01.642570+00:00"
---

# Vibe3D

## 出来ること

- READMEでは、Unreal EngineのMCP endpointにModelingServiceを登録し、約120個のツールからプリミティブ作成、ポリゴン編集、UV、ベイク、リギング、コリジョン、LODなどを扱えると説明している。エディター内のメッシュを整数ハンドルで参照し、Pythonからも同じ関数を呼べる。

## 目的・背景

- Unreal EditorのModeling Modeにある操作を、AIエージェントから呼び出せるツールセットとして提供するプロジェクト。READMEには、エージェントがビューポートを使わずにメッシュを構築・保存できると記載されている。

## 依存関係

- README記載の必須条件はUnreal Engine 5.8と、GeometryScripting、ToolsetRegistry、PythonScriptPlugin、EditorScriptingUtilitiesの各エンジンプラグイン。これらは依存関係として自動で有効化されるとREADMEにある。VibeUEとは併用できるが、依存しないと記載されている。

## 実行条件

- プロジェクトのPluginsディレクトリにリポジトリを配置し、プロジェクトをビルドしてからエディターのPlugins設定でVibe3Dを有効化し、再起動する手順。READMEの自動テスト手順では、エディターをフォアグラウンドで起動する必要があるとされている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、エディターPythonからModelingServiceでメッシュを作成し、箱を追加、上面を選択してinsetとextrudeを適用、XAtlasでUV展開し、Static Meshとして保存した後にConvexHullsでコリジョンを生成する。これはREADME掲載の手順例であり、実行結果は独立確認していない。

## 変更履歴

- 2026-12-26: 初回登録
