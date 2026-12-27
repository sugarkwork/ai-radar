---
name: "glslify"
genre: "other"
url: "https://github.com/glslify/glslify"
repo: "glslify/glslify"
license: "unknown"
stars: 2299
language: "JavaScript"
created: "2012-12-04"
updated: "2022-06-29"
forks: 87
open_issues: 63
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 149
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/RealMarvelX/status/2132073578103205910"]
fetched_at: "2026-12-27T04:21:42.329168+00:00"
---

# glslify

## 出来ること

- GLSLモジュールをnpmから取り込み、依存モジュールを解決して、利用するWebGLフレームワーク向けに単一のシェーダー文字列へまとめる。READMEはCLI、Node/Electronインターフェース、Browserify transformを記載している。

## 目的・背景

- READMEでは、コミュニティのシェーダー部品やエフェクト、技法を組み合わせやすくするstack.glエコシステムの中核コンポーネントと説明している。

## 依存関係

- Node.js/npm環境を前提とする手順が記載されている。GLSLモジュールはnpmで導入し、依存モジュールはnode_modulesに配置される。

## 実行条件

- READMEに記載のCLI・Browserify利用例はNode.js/npmを使用する。具体的なNode.js対応バージョンやOS要件は、提示されたREADME本文では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- CLIをグローバル導入する例は `npm install -g glslify`。GLSLファイルを処理する例は `glslify index.glsl -o output.glsl`。Browserify transformとしては `browserify -t glslify index.js -o bundle.js` と記載されている。

## 変更履歴

- 2026-12-27: 初回登録
