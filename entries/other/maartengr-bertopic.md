---
name: "BERTopic"
genre: "other"
url: "https://github.com/MaartenGr/BERTopic"
repo: "MaartenGr/BERTopic"
license: "MIT"
stars: 8003
language: "Python"
created: "2020-09-22"
updated: "2026-11-27"
forks: 937
open_issues: 485
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 32233
archived: false
flags: ["unverified"]
risk_notes: "投稿が示す「Xのバズ投稿のリバースエンジニアリング」用途は、添付READMEでは確認できません。READMEのQuick Startは英語の20 Newsgroupsデータを使う例です。実用性・再現性は未確認です。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/Shoumya23/status/2128781372731146712"]
fetched_at: "2026-12-05T10:26:26.026707+00:00"
---

# BERTopic

## 出来ること

- 公式READMEでは、Transformersとc-TF-IDFを利用して文書を密なクラスタにまとめ、解釈しやすいトピックを作成する手法として説明されています。ガイド付き、教師あり、半教師あり、階層型、動的、オンライン／増分、マルチモーダルなどの方式も案内されています。

## 目的・背景

- 文書群からトピックとその表現を得て、文書のテーマを解釈するためのPythonライブラリです。投稿ではXのバズ投稿のリバースエンジニアリング用ツールとして列挙されていますが、その具体的な利用手順や効果は添付READMEから確認できません。

## 依存関係

- READMEの基本インストールは `pip install bertopic` または `uv add bertopic` で、sentence-transformersを使う構成です。追加の埋め込みバックエンドとして `bertopic[flair,gensim,spacy,use]`、画像を扱う構成として `bertopic[vision]` が記載されています。

## 実行条件

- READMEのバッジはPython 3.10以上を示しています。Quick Startは `bertopic` の `BERTopic` と scikit-learn の `fetch_20newsgroups` を使い、英語の20 Newsgroups文書をモデルに渡す例です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の導入・実行例：
```bash
pip install bertopic
```
```python
from bertopic import BERTopic
from sklearn.datasets import fetch_20newsgroups

docs = fetch_20newsgroups(subset='all', remove=('headers', 'footers', 'quotes'))['data']
topic_model = BERTopic()
topics, probs = topic_model.fit_transform(docs)
```

## 変更履歴

- 2026-12-05: 初回登録
