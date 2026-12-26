---
name: "WSMs: World Snapshot Models"
genre: "image-gen"
url: "https://github.com/World-Snapshot/WSMs"
repo: "World-Snapshot/WSMs"
license: "unknown"
stars: 36
language: "Jupyter Notebook"
created: "2026-11-19"
updated: "2026-12-08"
forks: 5
open_issues: 0
commits_30d: 14
commit_cadence: "weekly"
commits_90d: 55
size_kb: 441237
archived: false
flags: ["unverified"]
risk_notes: "リポジトリ自体のライセンスはAPI上unknownで、README抜粋から確認できません。README記載の性能・効果は作者の説明であり、独立検証済みとは確認できていません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Machinedelusion/status/2124245968807936063"]
fetched_at: "2026-12-26T16:00:46.951820+00:00"
---

# WSMs: World Snapshot Models

## 出来ること

- READMEでは、WSM v1が画像を介してgeometry、motion、pose、physics、materials、semantics、audioなどの情報を扱う統一形式を掲げています。作者は1つの生成モデルで1,148の視覚タスクを検証したと説明しています。この数値や「視覚タスクを統合できる」という効果はREADME上の主張です。

## 目的・背景

- World Snapshot Graphics（`.wsg`）形式で複数種類の情報を256チャネル画像に符号化し、視覚タスクを生成形式で統合する構想として説明されています。READMEはWSM v1をその実装と位置づけています。

## 依存関係

- READMEの開発環境手順では、リポジトリとサブモジュールを取得し、Python 3.11のconda環境を作成して`WSM_v1/env/requirements.txt`をインストールします。推論用バックボーンとしてFLUX.2 Klein 4Bを指定パスに配置する説明もあります。

## 実行条件

- README記載の開発環境例はPython 3.11とcondaです。推論パイプラインは`pip install wsms`または`WSM_Quickstart.ipynb`から利用する案内があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 推論パイプラインを使う場合は`pip install wsms`、または`src/examples/WSM_Quickstart.ipynb`を実行する手順がREADMEにあります。リポジトリ開発向けには、recursive clone後にPython 3.11のconda環境を作り、`WSM_v1/env/requirements.txt`をインストールする例が示されています。

## 変更履歴

- 2026-12-26: 初回登録
