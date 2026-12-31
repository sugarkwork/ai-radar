---
name: "prop-forge"
genre: "coding-agent"
url: "https://github.com/ChaitanyaKis/prop-forge"
repo: "ChaitanyaKis/prop-forge"
stars: 1
forks: 1
open_issues: 0
size_kb: 63
language: "Python"
created: "2026-11-24"
updated: "2026-11-24"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 1
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/BeyondTheBoxCN/status/2138507946187276372"]
fetched_at: "2026-12-31T08:33:01.829722+00:00"
---

# prop-forge

## 出来ること

- Agent Skillとスクリプトで、実寸の部品から3Dプロップを構築し、CC0写真素材の適用、形状に沿った摩耗のベイク、Cyclesレビュー画像の作成、寸法・接地・テクスチャ・ポリゴン数などのチェック、glTF出力と再インポート確認を行う。READMEには素材検索・取得、レビュー、検査、シルエット比較のCLI例も掲載されている。

## 目的・背景

- ゲーム向けの現実的なプロップを、実物の寸法や構造を参照して作成し、レビューと計測チェックを経てゲームエンジンへ渡すためのワークフローとして説明されている。

## 依存関係

- README記載の要件はBlender 5.2以降とPython 3。テクスチャ取得にはインターネット接続が必要。Poly Haven APIを利用し、取得するテクスチャとモデルの提供元としてPoly HavenおよびambientCGが挙げられている。

## 実行条件

- Blenderをheadlessで利用する。レビュー描画はGPUで高速化できるが、GPUは必須ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、`skills/prop-forge`をスキルフォルダーへコピーして導入し、エージェントに作成したいプロップと制約を依頼する。スクリプト単体では`fetch_cc0.py`で素材を検索・取得し、`run.py`でビルド、レビュー、検査を実行できる。

## 変更履歴

- 2026-12-31: 初回登録
