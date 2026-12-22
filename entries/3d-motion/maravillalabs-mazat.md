---
name: "Mazat"
genre: "3d-motion"
url: "https://github.com/maravillalabs/mazat"
repo: "maravillalabs/mazat"
stars: 147
forks: 37
open_issues: 0
size_kb: 916963
language: "JavaScript"
created: "2026-12-17"
updated: "2026-12-21"
archived: false
license: "MIT"
commits_30d: 22
commits_90d: 22
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/Machinedelusion/status/2134455492038598775"]
fetched_at: "2026-12-21T13:16:52.391063+00:00"
---

# Mazat

## 出来ること

- Chibi・Anime・PS2スタイルのリグ付きキャラクターを作成し、髪型、衣装、配色、照明を調整できる。編集可能な .avatar.json の保存と VRM の書き出しに対応。READMEには VRM 1.0 ファイルの読み込みも記載されている。Unity、Unreal Engine、Godot、Blender向けの連携資料が案内されている。

## 目的・背景

- ゲームやアニメーション向けのキャラクター制作を、ブラウザの視覚エディターや保存済みプロジェクトを使ったAIエージェント編集で進めるためのツール。

## 依存関係

- ソースからの開発には npm ci を使用。MCP連携には Node.js 24 と、tools/mcp.js を起動するMCPクライアントが必要。デスクトップ版の起動には Python 3.10以降が必要。

## 実行条件

- ブラウザ版はオンラインエディターを利用。Windows・macOS向けデスクトップ版はZIPを展開し、public/library を保持する。Windowsでは Start Studio.cmd、macOSでは python3 launch.py を使用。READMEによればローカルサーバーは自分のコンピューターのみで待ち受ける。MITライセンス。持ち込み素材とデモの第三者素材には各素材の利用条件が適用される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. https://mazat.maravilla.fun/studio/ を開く。
2. テンプレートを選ぶか New character でスタイルと体型を指定する。
3. 髪型、衣装、色を調整する。
4. Save で .avatar.json を保存し、Export VRM で書き出す。
5. https://mazat.maravilla.fun/#play の Canopy Walk で + VRM を選択して読み込む。

## 変更履歴

- 2026-12-22: 初回登録
