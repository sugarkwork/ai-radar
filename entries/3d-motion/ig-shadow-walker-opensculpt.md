---
name: "openSculpt"
genre: "3d-motion"
url: "https://github.com/ig-shadow-walker/openSculpt"
repo: "ig-shadow-walker/openSculpt"
flags: ["unverified"]
risk_notes: "READMEの性能比較や作例の結果は作者による報告で、独立した再現確認はしていない。"
stars: 9
forks: 2
open_issues: 0
size_kb: 73871
language: "C++"
created: "2026-12-28"
updated: "2026-12-28"
archived: false
license: "GPL-3.0"
commits_30d: 3
commits_90d: 3
commit_cadence: "monthly"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/dextune/status/2138455105242579323"]
fetched_at: "2026-12-31T03:36:11.741187+00:00"
---

# openSculpt

## 出来ること

- ヘッドレスのスカルプトエンジン。スクリプトによるパーツ作成、ブラシ・マスク等でのスカルプト、参照画像との輪郭比較とフィット、複数画像からのモデル作成、パーツ統合、クワッドへのリトポロジー、GLB等の入出力をREADMEが案内している。Blender用素材配布ではなく、メッシュ制作ツール。

## 目的・背景

- READMEでは、エージェントがスクリプトで硬い形状を作り、ブラシで柔らかい形状を編集し、GLBとして出力するためのヘッドレスエンジンと説明している。形状生成用AIモデルは含まず、エージェントが処理を考え、openSculptがスカルプトを行うとしている。

## 依存関係

- Node.js 22以上が必要。READMEによるとエンジンはWebAssemblyで、リポジトリ内に含まれる。インストール手順は`npm install`と`npm link`。

## 実行条件

- READMEはローカルコンピューターでウィンドウ、アカウント、サーバーなしに動作すると説明している。コマンドライン、MCPサーバー、ライブラリとして利用でき、Claude Code、Codex、Cursor向けのセットアップ手順も記載。入出力形式はGLB、FBX、OBJ、STL、PLY、USD。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 22以上を用意し、`git clone https://github.com/ig-shadow-walker/openSculpt.git`、`cd openSculpt`、`npm install`、`npm link`、`opensculpt doctor`の順に実行する。エージェント連携は`opensculpt setup`。README記載の例では`opensculpt new chest`で作成を始め、`opensculpt export chest.glb`で出力する。

## 変更履歴

- 2026-12-31: 初回登録
