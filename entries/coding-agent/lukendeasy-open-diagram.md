---
name: "open-diagram"
genre: "coding-agent"
url: "https://github.com/lukendeasy/open-diagram"
repo: "lukendeasy/open-diagram"
license: "MIT"
stars: 492
language: "Rust"
created: "2026-11-18"
updated: "2026-12-20"
forks: 42
open_issues: 1
commits_30d: 10
commit_cadence: "weekly"
commits_90d: 79
size_kb: 10194
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/GitTrend0x/status/2125190362742374569"]
fetched_at: "2026-12-28T02:59:20.759692+00:00"
---

# open-diagram

## 出来ること

- Pythonスクリプトでパネル、タイル、線、グループを定義し、ラベルの寸法を測って配置した図をSVGとPNGで保存できる。ビルド時にパネルの衝突や線の交差などを検査し、問題箇所を名前付きで示す。Rust CLIも提供され、JSONとMermaidを読み込んで図を描画する。HTML出力にはドラッグ移動、ズーム、要素の強調表示などの操作がある。これらの機能説明はREADMEの記載に基づく。

## 目的・背景

- 密なアーキテクチャ図を短いPythonスクリプトで作成し、レイアウト上の問題を画像を見る前に検出することを目指す。READMEは、Claude CodeやCursorなどのAIエージェントからも利用する想定を説明している。

## 依存関係

- PythonパッケージはfontToolsとMCP toolkitを使用し、pipが依存パッケージを導入する。PNG生成にはGoogle Chrome、ChromiumまたはMicrosoft Edgeが必要。ブラウザーがなくてもSVGは出力される。

## 実行条件

- Python版はPython 3.10以降。基本導入は `pip install open-diagram`。Rust CLIはREADME記載のcargo installコマンドで導入できる。MCP対応アプリ向けの登録例として `claude mcp add open-diagram -- uvx open-diagram mcp` が示されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pip install open-diagram` で導入し、READMEの例のように `Diagram`、`Panel`、`Tile` を使って図と要素を定義する。`d.link(...)` で接続し、`d.save("quickstart")` を呼ぶとSVGとPNGを保存する。線が他のボックスを横切る場合は、READMEでは対象リンクまたは図に `routing="avoid"` を指定する方法も案内している。

## 変更履歴

- 2026-12-28: 初回登録
