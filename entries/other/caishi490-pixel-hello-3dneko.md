---
name: "Hello 3DNeko"
genre: "other"
url: "https://github.com/caishi490-pixel/hello-3dneko"
repo: "caishi490-pixel/hello-3dneko"
license: "Apache-2.0"
stars: 75
language: "Python"
created: "2026-11-24"
updated: "2026-12-21"
forks: 11
open_issues: 10
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 42259
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿は複数Agentが形状・トポロジー・材質・骨格などを分担すると説明していますが、READMEでは複数Agentの分担協業は設計中で、現状は単一Agent中心としています。 投稿の「キャラクター、衣服、髪などの修復を複数Agentで分担」という説明に対し、READMEでは複数Agentの分担協業は設計中で、現状は単一Agent中心とされています。複雑なキャラクターの一括実測例も補充中です。自動リトポロジー、共有UVアトラス、PBR/AOベイク、GREによる品質確認・ロールバックの各機能は、添付READMEの確認範囲では投稿の説明どおりの現行機能として確認できません。効果や再現性は独立検証していません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2131554640474914920"]
fetched_at: "2026-12-27T13:53:24.900829+00:00"
---

# Hello 3DNeko

## 出来ること

- READMEによると、PythonとBlenderを使うローカル3D制作・質検ワークベンチです。外部Agentから工程を呼び出す仕組み、部品ごとのモデリング、UV反投、無頭Blenderでの複数視点レンダリング、WebGL2ビューでの確認と局所修正を説明しています。ローカル記憶、Studio、MCPインターフェースも掲載されています。READMEは一部の作例と工程を実機で通したと報告していますが、複数Agentによる分担協業は設計中としています。

## 目的・背景

- Agentを使った3D制作の工程をまとめ、モデリングや検査で得た工芸・修正・審美・作業環境の情報をローカルに記録して再利用することを目指すプロジェクトです。READMEには現在の実装範囲と未完成の機能が分けて記載されています。

## 依存関係

- README記載の基本条件はPython 3.10以上とBlender 4.xまたは5.xです。外部Blenderプラグインや外部CDNは不要と説明されています。画像生成ツールや外部Agentを使う工程は、選択するツールや設定に依存します。

## 実行条件

- ソースからは、リポジトリのルートで `python -m pip install -e .` を実行後、`python run_pipeline.py studio --open` で起動する手順がREADMEにあります。READMEはWindows 10/11 x64向けのオンライン版も案内しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Python 3.10以上とBlender 4.xまたは5.xを用意し、リポジトリのルートで `python -m pip install -e .`、続けて `python run_pipeline.py studio --open` を実行します。Agentで作業する場合は、READMEの案内に従って `AGENTS.md` と `skills/hello-3dneko-pipeline/SKILL.md` を確認します。

## 変更履歴

- 2026-12-27: 初回登録
