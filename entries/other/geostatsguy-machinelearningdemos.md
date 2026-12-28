---
name: "MachineLearningDemos"
genre: "other"
url: "https://github.com/GeostatsGuy/MachineLearningDemos"
repo: "GeostatsGuy/MachineLearningDemos"
license: "CC-BY-SA-4.0"
stars: 415
language: "Jupyter Notebook"
created: "2024-09-24"
updated: "2024-09-30"
forks: 56
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 24326
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿文は各アルゴリズムに純Pythonの手書き実装があると主張する一方、対象リポジトリのREADMEは機械学習モデルの多くにscikit-learnを挙げている。書籍としての説明はREADMEで確認できないため、明示的な食い違いとしては扱わない。 投稿文の書籍としての紹介は、このREADMEでは確認できません。個別ノートブックの実行結果や再現性は未確認です。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/shenxiankk/status/2130937058596475358"]
fetched_at: "2026-12-28T03:38:33.645008+00:00"
---

# MachineLearningDemos

## 出来ること

- READMEによると、Pythonで一般的な機械学習ワークフローを扱う20超のデモがあります。線形・リッジ・LASSO・ベイズ線形回帰、ナイーブベイズ、k近傍法、決定木、ランダムフォレスト、勾配ブースティング、SVM、クラスタリング、主成分分析などが挙げられています。READMEは機械学習モデルの多くにscikit-learnを使うと記載しています。

## 目的・背景

- 作者は、データ分析・地球統計・機械学習の授業や学習者向けに、一般的なデータサイエンス課題を扱うワークフロー例をまとめたと説明しています。小規模でしばしば2次元の例を使い、実行時間と解釈のしやすさを意図した構成としています。

## 依存関係

- README記載の最低限の環境はPython 3.7.10、GeostatsPy、Matplotlib、NumPy、Pandas、SciPy、scikit-learnです。必要なデータセットはGeoDataSetsリポジトリにあり、各ワークフローからリンクされると説明されています。

## 実行条件

- READMEはGeostatsPyのNumba依存を理由に、Python 3.7.10を最低環境として挙げています。個別ノートブックのOS別条件や、現在の環境での互換性は確認できていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の導入手順は、GeostatsPyが未導入の場合にターミナルで `pip install geostatspy` を実行することです。その後、対象のワークフローノートブックとREADMEからリンクされたデータセットを用意します。ノートブックごとの追加手順はREADMEにまとまっていません。

## 変更履歴

- 2026-12-28: 初回登録
