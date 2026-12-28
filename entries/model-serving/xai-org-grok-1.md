---
name: "Grok-1"
genre: "model-serving"
url: "https://github.com/xai-org/grok-1"
repo: "xai-org/grok-1"
license: "Apache-2.0"
stars: 52289
language: "Python"
created: "2024-03-17"
updated: "2024-08-30"
forks: 8524
open_issues: 127
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 1008
archived: false
flags: ["unverified"]
risk_notes: "READMEは実行に十分なGPUメモリが必要としていますが、必要なGPU構成や実行時の性能は未記載です。READMEに記載された重みの取得先・方法とライセンス条件を確認して利用してください。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/kanta13jp1/status/2137553063993082059"]
fetched_at: "2026-12-28T17:17:18.446637+00:00"
---

# Grok-1

## 出来ること

- 公式READMEによると、JAXの例コードでGrok-1のチェックポイントを読み込み、テスト入力に対するサンプルを生成できます。モデル仕様として314Bパラメータ、MoE構造、最大コンテキスト長8192トークンを記載しています。

## 目的・背景

- READMEは、このリポジトリをGrok-1オープンウェイトモデルの読み込みと実行のためのJAX例コードと説明しています。MoE層の実装は効率性よりも、カスタムカーネルなしでモデルの正しさを検証する目的を優先したものと記載されています。

## 依存関係

- READMEの手順では、リポジトリのrequirements.txtに記載された依存関係をpipでインストールします。個別の依存パッケージやバージョンは、添付READMEの範囲では確認できません。

## 実行条件

- チェックポイントを取得して`checkpoints/ckpt-0`に配置し、`pip install -r requirements.txt`の後に`python run.py`を実行します。READMEは、314Bパラメータのモデルを試すには十分なGPUメモリを持つマシンが必要としていますが、具体的なGPU要件は記載していません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの例は、チェックポイントを`checkpoints/ckpt-0`に配置し、依存関係をインストールして`python run.py`を実行する手順です。重みの取得方法として、READMEはtorrentまたはHugging Face Hubからの取得例を掲載しています。

## 変更履歴

- 2026-12-28: 初回登録
