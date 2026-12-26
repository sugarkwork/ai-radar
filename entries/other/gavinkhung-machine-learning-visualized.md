---
name: "Machine Learning Visualized"
genre: "other"
url: "https://github.com/gavinkhung/machine-learning-visualized"
repo: "gavinkhung/machine-learning-visualized"
license: "MIT"
stars: 2179
language: "TeX"
created: "2025-03-15"
updated: "2026-08-19"
forks: 209
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 19148
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、各アルゴリズムのノートブックは別リポジトリにあり、このリポジトリには含まれない。投稿が述べる学習過程の可視化や収束の説明はREADME上の記述であり、独立した動作確認はしていない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Chenfacai0/status/2132305072507990249"]
fetched_at: "2026-12-26T20:39:37.200534+00:00"
---

# Machine Learning Visualized

## 出来ること

- 機械学習アルゴリズムのノートブックを集めたJupyter Bookを構成してビルドできる。READMEによると、ノートブックの出力には学習中のアルゴリズム可視化が含まれ、Marimo製の対話型ノートブックでは重みが損失関数に与える影響を確認できる。各アルゴリズムのノートブックは別のGitHubリポジトリで管理され、このリポジトリには含まれない。

## 目的・背景

- READMEは、機械学習アルゴリズムを第一原理から実装し、数学的に導出するJupyter Bookとして説明している。

## 依存関係

- READMEに記載されたビルド方法は、Jupyter Book CLI、Docker Compose、またはDocker。ノートブック取得には同梱の`download_notebooks.sh`を使う。追加の依存関係や各ノートブックの実行要件はREADMEからは確認できない。

## 実行条件

- ローカルでビルドする場合、手順に従ってノートブックを取得した後、Jupyter Book CLIまたはDocker系の方法でビルドする。生成物は`_build/html/index.html`から開く。READMEには対応OSや必要なバージョンの明記はない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：
1. `chmod +x ./download_notebooks.sh`
2. `./download_notebooks.sh`
3. `pip install -U jupyter-book`
4. `jupyter-book build .`
5. `_build/html/index.html`を開く

## 変更履歴

- 2026-12-26: 初回登録
