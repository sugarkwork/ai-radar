---
name: "fcp-mcp-server"
genre: "mcp-server"
url: "https://github.com/DareDev256/fcp-mcp-server"
repo: "DareDev256/fcp-mcp-server"
flags: ["unverified"]
risk_notes: "READMEはClaudeとFinal Cut Pro向けの説明で、投稿文にあるMuseでの導入・実行をこのリポジトリで確認したものではない。"
stars: 199
forks: 36
open_issues: 0
size_kb: 123162
language: "Python"
created: "2026-01-18"
updated: "2026-12-27"
archived: false
license: "MIT"
commits_30d: 91
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/SenorEmperor/status/2130825951386931595"]
fetched_at: "2026-12-28T07:09:50.775390+00:00"
---

# fcp-mcp-server

## 出来ること

- READMEによると、MCPツール経由でFinal Cut Proのタイムラインを表示し、カット、マーカー追加、ラフカット作成などを行う。編集内容はジャーナルに記録され、取り消し可能と説明されている。

## 目的・背景

- Final Cut Proを会話型エージェントから操作するためのサーバー。READMEではFCPXMLの読み書きを使い、プラグインやパッチを使わない構成としている。

## 依存関係

- README記載のセットアップ例は `uvx fcp-mcp-server` を使い、Claude MCPに `FCP_PROJECTS_DIR` を設定する。Python 3.10以降が必要。

## 実行条件

- READMEにはFinal Cut Pro for Mac 10.4〜12.4対応、13.0は一部確認とある。プロジェクトを開いて操作する手順が示されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例: `claude mcp add fcpxml -e FCP_PROJECTS_DIR=~/Movies -- uvx fcp-mcp-server` を実行し、Final Cut Proでプロジェクトを開いてClaudeに取得・編集を依頼する。File → Export XML…から手動で書き出す方法も記載されている。

## 変更履歴

- 2026-12-28: 初回登録
