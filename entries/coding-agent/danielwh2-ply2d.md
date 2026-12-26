---
name: "ply2d"
genre: "coding-agent"
url: "https://github.com/danielwh2/ply2d"
repo: "danielwh2/ply2d"
license: "MIT"
stars: 3173
language: "TypeScript"
created: "2026-11-20"
updated: "2026-12-17"
forks: 248
open_issues: 7
commits_30d: 24
commit_cadence: "daily"
commits_90d: 52
size_kb: 8601
archived: false
flags: []
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/GitTrend0x/status/2124103072334922005"]
fetched_at: "2026-12-26T12:18:45.267093+00:00"
---

# ply2d

## 出来ること

- `.glb`、`.obj`、`.vox`、`.aseprite`、PNGスライス画像などを読み込み、WebGLを使わず2Dキャンバス上に陰影や輪郭付きの擬似3Dスプライトとして描画するTypeScriptライブラリ。4方向の正投影画像からvisual-hull carvingでボリュームを作る機能もREADMEに記載されている。React、Godot 4、Phaser 3、Unity向けアダプターと、コーディングエージェント用スキルを含む。

## 目的・背景

- READMEでは、3Dモデルやスライス画像を2Dキャンバス上の回転可能なピクセルアート風スプライトとして扱う用途を示している。X投稿は4枚の画像からの生成を紹介しているが、README上の説明は「4 orthographic views」であり、投稿にある頂視・側視・正面・背面という内訳はREADMEでは確認できない。

## 依存関係

- READMEによると、Vanilla JS、TypeScript、CLIは依存関係なし。Reactは`>= 18 < 20`の任意peer dependency。

## 実行条件

- ライブラリとCLIはNode.js 20以上、またはモダンブラウザーで利用可能とREADMEに記載。Vanilla JS、TypeScript、CLIはPython不要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 20以上の環境では`npm i ply2d`で導入できる。CLIでモデルを変換する例は`npx ply2d convert model.glb -o out --resolution 36 --colors 32 --fill --sheet 16`。エージェント用スキルはREADMEに`npx skills add danielwh2/ply2d`と記載されている。

## 変更履歴

- 2026-12-26: 初回登録
