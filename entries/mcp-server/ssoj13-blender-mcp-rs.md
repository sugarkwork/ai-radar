---
name: "blender-mcp-rs"
genre: "mcp-server"
url: "https://github.com/ssoj13/blender-mcp-rs"
repo: "ssoj13/blender-mcp-rs"
license: "unknown"
stars: 6
language: "Rust"
created: "2026-10-06"
updated: "2026-10-30"
forks: 0
open_issues: 4
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 7
size_kb: 3303
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: X投稿はツール数を26とする一方、提示された公式READMEは241（シーン233、プロセス管理5、知識検索3）と記載。資料間の版・時点の差は不明。 X投稿は26 toolsと述べていますが、提示されたREADMEは241 tools（シーン操作233、プロセス管理5、知識検索3）と記載しています。投稿とREADMEの版・時点の差は確認できていません。READMEではBlender 5.2 LTSを対象としています。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/RoundtableSpace/status/2130607134966727106"]
fetched_at: "2026-12-28T15:45:15.761896+00:00"
---

# blender-mcp-rs

## 出来ること

- MCPクライアントからBlenderを操作するサーバー。READMEでは241 toolsと説明し、シーン操作233、Blenderプロセス管理5、組み込み知識ベース検索3に分類しています。オブジェクト、メッシュ、マテリアル、ノード、アニメーション、リグ、物理、レンダー等の操作を挙げています。ノード機能はBlenderのノード型とソケット情報を読み取り、ノードグラフの構築・取得・編集に対応するとREADMEにあります。

## 目的・背景

- Rust製のMCPサーバーとBlender内で動くRust拡張を同じツール定義から構成する設計です。READMEによると、Blenderの`bpy`はBlenderのPythonプロセス内でのみ利用できるため、薄いPythonアドオンがローカルIPCで命令を受け取り、Blenderのメインスレッド上でRust側の処理を呼び出します。

## 依存関係

- README記載の要件はBlender 5.2 LTS、Rust 1.85以上（edition 2024）、`bootstrap.py`用のPython 3（標準ライブラリのみ）です。IPCにはWindowsのnamed pipeまたは他OSのUnix socketを使用すると説明されています。

## 実行条件

- READMEのQuick Startは`python bootstrap.py b`でサーバーとPython拡張をビルドし、`python bootstrap.py d`でアドオンと拡張を配備、`python bootstrap.py i`で利用するAIエージェントに登録する手順です。その後、Blenderのアドオン設定からMCP Serverを有効化してMCPを開始するか、エージェントにBlender起動を任せます。READMEには手動でMCP設定を登録する例もあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得後、READMEに従い`python bootstrap.py b`、`python bootstrap.py d`、`python bootstrap.py i`を順に実行します。Blenderでアドオンを有効化してMCPを開始すると、エージェントからツールを利用できます。実行にはREADME記載のBlender 5.2 LTS、Rust 1.85以上、Python 3が必要です。

## 変更履歴

- 2026-12-28: 初回登録
