---
name: "RuneFlora"
genre: "other"
url: "https://github.com/SamG-Coder/runeflora"
repo: "SamG-Coder/runeflora"
license: "MIT"
stars: 9
language: "JavaScript"
created: "2026-12-04"
updated: "2026-12-04"
forks: 2
open_issues: 6
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 142
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能・手順は作者の説明に基づきます。実用性と再現性は独立確認していません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2131788673431539845"]
fetched_at: "2026-12-27T08:01:15.224191+00:00"
---

# RuneFlora

## 出来ること

- 公式READMEによると、RustとWebAssemblyを使うブラウザー上のプロシージャル植生エディターです。樹木、針葉樹、ヤシ、低木、草、シダ、花、サボテン、キノコの9種類のシード付きジェネレーターを備え、JavaScriptのPlant Scriptsで新しいジェネレーターも作成できます。Rune Blockを積み重ねてタイル可能なアルベド／アルファ、法線、ORM、高さ、発光マップを作成でき、モデルはGLB、glTF、OBJ+MTL、PLY、STL、マテリアルパックはUnity URP、Godot 4、汎用PBR形式で出力できるとREADMEに記載されています。

## 目的・背景

- READMEでは、ブラウザー内で植物を作成・編集し、AIエージェントからMCP経由で操作できるエディターとして紹介されています。新規プロジェクトは空の状態で始まり、任意でStarter PackやSample Gardenを読み込めるとの説明があります。

## 依存関係

- READMEのローカル実行要件は、安定版Rust、`wasm32-unknown-unknown`ターゲット、`wasm-pack`、開発サーバー用のPython 3です。

## 実行条件

- READMEでは、エディターはブラウザーで開いて利用し、MCPサーバーもページ内で動作すると説明されています。ローカル実行ではREADME記載のRust／WebAssembly環境とPython 3が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Plant Scriptの手順例として、MCPの`get_script_api`でAPIリファレンスとテンプレートを取得し、`create_script`に名前、パラメーター、`generate(p, api)`関数を渡してジェネレーターを作成、`capture_view`で表示を取得し、`export_model`でGLBを書き出す方法がREADMEに掲載されています。ローカル起動手順はREADMEの「Running locally」を参照してください。

## 変更履歴

- 2026-12-27: 初回登録
