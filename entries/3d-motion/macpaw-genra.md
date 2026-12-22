---
name: "GenRA"
genre: "3d-motion"
url: "https://github.com/MacPaw/GenRA"
flags: ["unverified"]
risk_notes: "ライセンスは取得済み情報では不明。投稿の約30倍のトークン圧縮は添付READMEで確認できず、掲載内容から除外した。対応する自然言語は不明。 GitHub APIでライセンスを確認できていません。"
repo: "MacPaw/GenRA"
stars: 10
forks: 0
open_issues: 0
size_kb: 26257
language: "Python"
created: "2026-08-12"
updated: "2026-12-14"
archived: false
license: "unknown"
commits_30d: 2
commits_90d: 2
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/cutetoxicguy/status/2134551882739622000"]
fetched_at: "2026-12-21T07:09:35.467861+00:00"
---

# GenRA

## 出来ること

- READMEによると、OpenUSDのリグ・スキニング・形状を保持し、LLMで関節の疎なキーフレームを生成してUSDに書き戻す。既存アニメーションの修正、例示アニメーションの選択、Blenderによる任意のプレビューにも対応する。

## 目的・背景

- ユーザー提供のリグ付きモデルに対して、自然言語の指示と例示を使い、動作を生成・修正する研究実装。READMEではECCV Workshopsの研究に付随するコードと説明されている。

## 依存関係

- 主要依存関係は openai、usd-core、numpy、Pillow、numba。リグ画像または動画のレンダリングにはBlenderが必要。現行実装はOpenAI Responses APIを使用する。

## 実行条件

- Python 3.10以上。ローカルのソースチェックアウトとOPENAI_API_KEYが必要。BlenderがPATHにない場合はBLENDER_BINを設定する。生成時の例示は同じリグのアニメーションを1件以上用意する。REFINEではベースUSDに既存アニメーションが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリ直下で `python -m venv .venv`、`source .venv/bin/activate`、`pip install -r requirements.txt`、`export PYTHONPATH="$(pwd)/src"` を実行し、OPENAI_API_KEYを設定する。READMEのgenerate_animation例に従い、AnimationFileでベースと同一リグの例示を指定する。参照スクリプトを使う場合はキー設定を確認し、examples/に移動して `python generation.py` を実行する。

## 変更履歴

- 2026-12-22: 初回登録
