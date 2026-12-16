---
name: "FLUX"
genre: "image-gen"
url: "https://github.com/black-forest-labs/flux"
repo: "black-forest-labs/flux"
license: "Apache-2.0"
stars: 26110
language: "Python"
created: "2024-08-01"
updated: "2025-07-31"
forks: 1942
open_issues: 223
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 37489
archived: false
flags: ["unverified"]
risk_notes: "モデルごとにライセンスが異なる。FLUX.1 [dev]系は非商用ライセンスと記載され、商用利用には別途ライセンス条件の確認が必要。READMEに記載の導入・実行条件の実用性は独立検証していない。"
type: "repo"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/Karloeb0/status/2132977757197905929"]
fetched_at: "2026-12-16T15:03:03.969844+00:00"
---

# FLUX

## 出来ること

- READMEによると、このリポジトリにはFLUXのオープンウェイトモデルで画像を生成・編集するための最小推論コードが含まれる。モデル一覧では、テキストから画像生成、インペイント／アウトペイント、構造条件付け、画像バリエーション、画像編集を用途として挙げている。

## 目的・背景

- Black Forest Labsが公開するFLUXオープンウェイトモデルをローカルで扱うための推論コード。READMEはAPIによる利用も案内している。

## 依存関係

- READMEの通常導入例はPython 3.10の仮想環境を作成し、`pip install -e ".[all]"`を実行する。TensorRT対応の導入例では、enrootとNVIDIA PyTorchイメージを使用し、`pip install -e ".[tensorrt]" --extra-index-url https://pypi.nvidia.com`を実行する。

## 実行条件

- READMEは、ローカル導入にPython 3.10を指定している。TensorRT対応を使う場合はNVIDIA PyTorchイメージを使う別手順が示されている。各モデルのウェイトと利用条件はモデルごとに異なり、READMEの一覧ではFLUX.1 [schnell]をApache-2.0、FLUX.1 [dev]系をFLUX.1-dev Non-Commercial Licenseとしている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の通常導入手順は、`git clone https://github.com/black-forest-labs/flux`で取得し、リポジトリ内で`python3.10 -m venv .venv`、`source .venv/bin/activate`、`pip install -e ".[all]"`を実行する。商用利用時の使用量追跡例では、`BFL_API_KEY`環境変数を設定し、`python -m flux kontext --track_usage --prompt "replace the logo with the text 'Black Forest Labs'"`を実行する。READMEはこの追跡処理をオープンウェイトモデルの商用利用時に必要としていると説明している。

## 変更履歴

- 2026-12-16: 初回登録
