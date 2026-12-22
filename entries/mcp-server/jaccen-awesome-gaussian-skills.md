---
name: "Awesome Gaussian Skills"
genre: "mcp-server"
url: "https://github.com/jaccen/Awesome-Gaussian-Skills"
repo: "jaccen/Awesome-Gaussian-Skills"
license: "Apache-2.0"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿の1,292 methodsという件数はREADMEの1,356 methodsと異なる。 元投稿は1,292 methodsとしていますが、READMEは1,356 methodsと記載しています。READMEによればMCPの34ツール中13個はexperimental stubsです。各ツールの実動作は独立確認していません。"
stars: 246
forks: 20
open_issues: 1
size_kb: 49710
language: "HTML"
created: "2026-04-28"
updated: "2026-12-21"
archived: false
commits_30d: 35
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/hsianghui/status/2134256470145523751"]
fetched_at: "2026-12-21T21:04:15.281062+00:00"
---

# Awesome Gaussian Skills

## 出来ること

- READMEは、3DGS研究手法の検索・分類に使えるカタログと、AIエージェント向けの18スキル、MCPサーバーを案内しています。MCPのツール例としてシーンの読み込み、カメラ設定、Gaussian編集、フレーム描画、スカルプト処理を挙げています。

## 目的・背景

- 3DGS関連の論文・手法を探すためのカタログを、インタラクティブなエクスプローラーやエージェント向けスキル、MCP経由でも利用できるようにする構成です。

## 依存関係

- スキルは個別のSKILL.mdとして配置されています。MCPクライアント向け設定例ではNodeを起動コマンドとして指定しています。詳細はREADMEおよびMCPサーバーのREADMEを参照してください。

## 実行条件

- READMEのクイックスタートでは、リポジトリをcloneし、Claude Codeならskillsの内容を.claude/へ、Cursorなら.cursor/rules/へコピーする手順を示しています。MCPを使う場合は、クライアント別設定例を参照し、stdio transportでNodeからサーバーを起動する構成が記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `git clone https://github.com/jaccen/Awesome-Gaussian-Skills.git`を実行します。2. 利用するエージェントに合わせ、Claude Codeでは`cp -r Awesome-Gaussian-Skills/skills/* .claude/`、Cursorでは`cp -r Awesome-Gaussian-Skills/skills/* .cursor/rules/`でスキルを配置します。READMEは配置後の質問例として「Compare 3DGS and 2DGS rendering formulations」を挙げています。

## 変更履歴

- 2026-12-22: 初回登録
