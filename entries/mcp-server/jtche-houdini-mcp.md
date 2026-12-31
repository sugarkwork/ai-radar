---
name: "Houdini MCP"
genre: "mcp-server"
url: "https://github.com/JTCHE/houdini-mcp"
repo: "JTCHE/houdini-mcp"
license: "MIT"
language: "Python"
created: "2026-06-17"
updated: "2026-12-29"
forks: 1
open_issues: 1
commits_30d: 40
commit_cadence: "daily"
commits_90d: 100
size_kb: 6181
archived: false
flags: ["unverified"]
risk_notes: "READMEはHoudini 20.5、21.0、22.0対応を掲示している。実際の環境での動作は未確認。executeはHoudiniセッション内で任意のPythonを実行するため、READMEは作業の保存を警告している。"
stars: 20
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/cutetoxicguy/status/2137934170504528034"]
fetched_at: "2026-12-31T11:55:59.518463+00:00"
---

# Houdini MCP

## 出来ること

- Claude、Codex、Gemini、Cursor、opencode、piなどのエージェントからHoudiniに接続するMCPサーバー。シーン概要、ノード、ジオメトリ、USDステージの確認、ノード編集、パラメータ設定、ノード接続、HDA操作、バッチ処理、cook・render・PDG・playbar・scene file操作に対応するとREADMEに記載。captureはviewport、camera、4 views、flipbookを扱う。`execute`はHoudini内でPython、HScript、expressions、VEX checkを実行する。README記載の機能説明で、独立した動作検証ではない。

## 目的・背景

- Houdiniセッションにエージェントを接続し、HoudiniのMarkdown形式ドキュメントとviewport画像をフィードバックに使うワークフローを提供する。READMEは、Houdiniが開いていない場合にはheadless `hython`を起動でき、viewport確認が必要な場合はGUIセッションを起動できると説明している。

## 依存関係

- README記載: Python 3.10以上、Houdini、uv。flipbook動画のエンコードにffmpegを使用する。ドキュメント取得にhoudinimd-docsを使用。piクライアントでは`pi-mcp-adapter`が別途必要。

## 実行条件

- READMEはHoudini 20.5、21.0、22.0を掲示。Windows、macOS、Linux向けの導入方法を掲載。MCPサーバーはHoudiniインストール内の`hython`または要求時の`houdini`を起動し、Houdini内のプラグインとはlocalhostで通信する。headlessセッションではviewport captureが使えず、GUI起動が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- uvを使う場合は`uv tool install houdini-mcp-server`に続けて`houdinimcp-install`を実行し、Houdiniと利用するAIクライアントを再起動する。Claude Codeでは`claude mcp add --transport stdio houdini -- houdinimcp-bridge`による手動設定例もREADMEにある。

## 変更履歴

- 2026-12-31: 初回登録
