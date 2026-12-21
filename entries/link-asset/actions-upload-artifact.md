---
name: "actions/upload-artifact"
genre: "link-asset"
url: "https://github.com/actions/upload-artifact"
repo: "actions/upload-artifact"
license: "MIT"
stars: 4284
language: "TypeScript"
created: "2019-06-18"
updated: "2026-10-07"
forks: 1125
open_issues: 273
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 4
size_kb: 18631
archived: false
flags: ["unverified"]
risk_notes: "投稿は複数リポジトリを組み合わせたマルチエージェント開発ワークフローを説明しているが、この対象リポジトリはそのうちのCIインフラ用リンクとして列挙されている。READMEで確認できるのはActions成果物のアップロード機能であり、投稿にあるエージェント分離、パッチ比較、レビュー工程への適合性は確認できない。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/AKhomssi/status/2134789695469154686"]
fetched_at: "2026-12-21T03:20:15.977204+00:00"
---

# actions/upload-artifact

## 出来ること

- GitHub Actionsのワークフロー実行から、ファイル、ディレクトリ、ワイルドカードで指定したファイル群をActions Artifactとしてアップロードできる。READMEには保存期間、圧縮レベル、同名Artifactの上書き、隠しファイルの包含などの設定も記載されている。

## 目的・背景

- ワークフロー実行で生成したデータをArtifactとして保存し、後続の利用やダウンロードに使うためのAction。

## 依存関係

- READMEでは内部で@actions/artifactパッケージを利用すると説明している。

## 実行条件

- GitHub Actionsのワークフローで`actions/upload-artifact@v7`を使用する例がある。READMEによるとv4以降はGitHub Enterprise Serverで未対応で、GHESではv3.2.2またはv3.2.2-node20を使う必要がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ワークフローのstepに`uses: actions/upload-artifact@v7`を追加し、`with`で`name`と必須の`path`を指定する。例：`- uses: actions/upload-artifact@v7`、`with:`、`name: my-artifact`、`path: path/to/artifact/`。

## 変更履歴

- 2026-12-21: 初回登録
