---
name: "DVC (Data Version Control)"
genre: "other"
url: "https://github.com/treeverse/dvc"
repo: "treeverse/dvc"
license: "Apache-2.0"
stars: 16066
language: "Python"
created: "2017-03-04"
updated: "2026-12-25"
forks: 1372
open_issues: 268
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 12
size_kb: 21050
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・実行条件。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/AKhomssi/status/2137337737070186827"]
fetched_at: "2026-12-28T13:19:24.677368+00:00"
---

# DVC (Data Version Control)

## 出来ること

- Gitリポジトリにデータやモデルのバージョン情報を置き、実体はキャッシュやクラウド等のリモートストレージで管理する。データ処理パイプラインを定義して変更の影響を受ける工程を実行し、実験結果を追跡・比較できる。VS Code拡張は実験追跡とデータ管理に対応するとREADMEに記載されている。

## 目的・背景

- 再現可能な機械学習プロジェクトの開発を支援するツールとして説明されている。データ管理、パイプライン、実験管理を既存のGitワークフローに接続する。

## 依存関係

- READMEでは、Pythonでの導入時にリモートストレージの種類に応じた任意依存関係（s3、gs、azure、oss、ssh等）が必要になる場合があると説明されている。

## 実行条件

- Linux、Windows、macOS向けの導入手段がREADMEに記載されている。pip、conda、brew、choco、snap、OS別パッケージ等を利用できる。VS Code拡張を使う場合もDVC本体を別途インストールする必要がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、`git add train.py params.yaml`でコード等をGitに追加し、`dvc add images/`でデータを追跡する。`dvc stage add`で入力依存関係・出力・実行コマンドを定義し、`dvc exp run -n exp-baseline`で実験を実行、`dvc exp show`で比較する。データ共有は`dvc remote add myremote -d s3://mybucket/image_cnn`の後に`dvc push`を実行する。

## 変更履歴

- 2026-12-28: 初回登録
