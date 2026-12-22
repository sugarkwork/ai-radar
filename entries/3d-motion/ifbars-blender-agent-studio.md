---
name: "Blender Agent Studio"
genre: "3d-motion"
url: "https://github.com/ifBars/blender-agent-studio"
repo: "ifBars/blender-agent-studio"
stars: 155
forks: 19
open_issues: 11
size_kb: 989
language: "TypeScript"
created: "2026-07-25"
updated: "2026-12-20"
archived: false
license: "MIT"
commits_30d: 1
commits_90d: 37
commit_cadence: "monthly"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/h0russs/status/2122037890712580318"]
fetched_at: "2026-12-21T12:44:54.756556+00:00"
---

# Blender Agent Studio

## 出来ること

- READMEによると、モデル・環境・キャラクターの制作、Geometry Nodes、リギング、アニメーション、レンダリングに対応する。編集可能な .blend と生成用Pythonソースを出力する。任意のStudio Liveアドオンではビューポートの表示や選択オブジェクトの共有ができる。自動チェックは形状や書き出しの問題を検出する用途で、見た目の評価には画像の確認が必要。

## 目的・背景

- 自然言語の依頼を制作工程に分解し、ローカルのBlenderでシーンを構築・検査・修正するためのツール。READMEは掲載画像を選定された一例と明記し、比較例には失敗したチェックや評価のばらつきも含まれると説明している。

## 依存関係

- CodexまたはClaude Code、Blender、Bun 1.3.5以上が必要。READMEではBlender 5.2 LTSをテスト済みの版としている。プラグインには専門スキルとローカルMCPサーバーが含まれる。既存のエージェントに加えて別サービスのAPIキーや契約は不要と説明されている。

## 実行条件

- Blenderをローカルで実行する。実行ファイルはツールのblenderPath、環境変数BLENDER_EXECUTABLE、PATH、標準インストール先の順に探索する。Windows、macOS、Linuxの探索先がREADMEに記載されている。指定したパスが無効なら報告される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Codexでは `codex plugin marketplace add ifBars/blender-agent-studio`、続いて `codex plugin add blender-agent-studio@blender-agent-studio` を実行する。
2. 新しいタスクを開始し、`Check my Blender Agent Studio setup.` と依頼する。
3. `Use Blender Agent Studio to build a walnut desk lamp. Give it warm lighting, render it from two angles, and save the .blend and Python source.` と依頼する。
4. 出力画像を開いて見た目を確認する。Blenderが見つからない場合は、BLENDER_EXECUTABLEに実行ファイルの絶対パスを設定し、その環境からエージェントを起動する。

## 変更履歴

- 2026-12-22: 初回登録
