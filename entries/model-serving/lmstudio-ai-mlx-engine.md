---
name: "mlx-engine"
genre: "model-serving"
url: "https://github.com/lmstudio-ai/mlx-engine"
repo: "lmstudio-ai/mlx-engine"
license: "MIT"
stars: 1217
language: "Python"
created: "2024-10-07"
updated: "2026-12-23"
forks: 147
open_issues: 98
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 11
size_kb: 1228
archived: false
flags: []
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/RoundtableSpace/status/2132101984501051709"]
fetched_at: "2026-12-27T02:34:42.462116+00:00"
---

# mlx-engine

## 出来ること

- LM Studio向けのApple MLX推論エンジン。READMEにはMLXテキスト生成モデル、対応するビジョンモデル、投機的デコードを使う単独デモの手順が記載されている。

## 目的・背景

- LM StudioでApple MLXを使うためのエンジン。READMEによると、Mac版LM Studio 0.3.4以降にはmlx-engineが同梱されている。

## 依存関係

- 単独デモのREADME記載条件はmacOS 14.0以降、Python 3.11。requirements.txtから依存パッケージをインストールする。構成要素としてmlx-lm、Outlines、mlx-vlmを挙げている。

## 実行条件

- LM Studio経由の利用はMac版LM Studio 0.3.4以降。単独デモはmacOS 14.0以降とPython 3.11が必要。モデルの取得にはlms CLIを使う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 単独デモはリポジトリをcloneし、任意でPython 3.11の仮想環境を作成して有効化後、`pip install -U -r requirements.txt`を実行する。テキストモデルは`lms get mlx-community/Meta-Llama-3.1-8B-Instruct-4bit`で取得し、`python demo.py --model mlx-community/Meta-Llama-3.1-8B-Instruct-4bit`で実行する。独自プロンプトは`--prompt`で渡せる。

## 変更履歴

- 2026-12-27: 初回登録
