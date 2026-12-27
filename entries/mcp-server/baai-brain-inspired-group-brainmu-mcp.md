---
name: "Brainμ MCP"
genre: "mcp-server"
url: "https://github.com/BAAI-Brain-Inspired-Group/brainmu-mcp"
repo: "BAAI-Brain-Inspired-Group/brainmu-mcp"
license: "Apache-2.0"
stars: 16
language: "Python"
created: "2026-12-23"
updated: "2026-12-25"
forks: 1
open_issues: 0
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 6
size_kb: 1087
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能説明および合成データでの検証例は、独立した実機検証を示すものではありません。新規記録の処理には別途モデルのダウンロードが必要で、データセットや例示録音には各自のライセンス・帰属条件が適用されます。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/wquguru/status/2136754814436663660"]
fetched_at: "2026-12-27T01:14:58.214767+00:00"
---

# Brainμ MCP

## 出来ること

- Brainμ MCPは神経科学研究向けのMCPサーバーです。AIエージェントをBrainTokenモデルとBrainRosettaデータプラットフォームに接続し、自然言語で神経データを解析したり仮説を調べたりする用途を説明しています。神経記録を離散トークンや連続表現に変換し、イベントログ・行動・動画の観測を試行に対応付けて同じ区間のトークンを選択する手順も案内されています。

## 目的・背景

- 神経活動と刺激・行動の関係を調べるため、神経活動の表現を用いたモデル学習や解析をエージェント経由で行うことを目的としています。トークン化で保持される情報を調べる方法として、元信号と再構成信号の双方で同じ神経科学解析を行い、結果を比較する例をREADMEが示しています。

## 依存関係

- 初回セットアップではuvを使ってPython 3.12をローカルに導入する方法、またはPython 3.12以上を用意してvenvとensurepipを使う方法が記載されています。新しい記録の処理には別途モデルのダウンロードが必要です。

## 実行条件

- README記載の初回手順はLinuxまたはmacOSでリポジトリのルートから実行します。`./scripts/setup_env.sh --no-register`の後に`.venv/bin/python examples/verify_mcp.py`を実行すると、モデル重みやクライアント設定なしでローカルサーバーを起動し、CPU上で合成キー押下を3試行に対応付ける例です。READMEは期待値を`[1, 2, 0]`と未対応キー1件としています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリのルートで`./scripts/setup_env.sh --no-register`を実行し、続けて`.venv/bin/python examples/verify_mcp.py`を実行します。CodexまたはClaude Codeに接続する場合は`./scripts/setup_env.sh`をフラグなしで実行すると、検出されたクライアントの登録とエージェントスキルの導入を行うとREADMEにあります。

## 変更履歴

- 2026-12-27: 初回登録
