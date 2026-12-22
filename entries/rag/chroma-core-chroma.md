---
name: "Chroma"
genre: "rag"
url: "https://github.com/chroma-core/chroma"
repo: "chroma-core/chroma"
stars: 29922
forks: 2679
open_issues: 1054
size_kb: 891067
language: "Rust"
created: "2022-10-05"
updated: "2026-12-18"
archived: false
license: "Apache-2.0"
commits_30d: 2
commits_90d: 34
commit_cadence: "monthly"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/RealMarvelX/status/2134880497083822092"]
fetched_at: "2026-12-21T07:27:41.783200+00:00"
---

# Chroma

## 出来ること

- 文書をコレクションに登録し、クエリに類似する文書を検索できる。READMEでは埋め込みの自動生成と独自の埋め込みの指定、メタデータや文書内容によるフィルターを説明している。検索品質や速度の実測値はREADMEにない。

## 目的・背景

- AI向けのオープンソースデータ基盤。文書の埋め込みと検索を利用するアプリケーションの試作に使える。

## 依存関係

- Pythonクライアントは `chromadb` をpipで導入する。JavaScript向けにはnpmで同名パッケージを導入する手順が記載されている。その他の依存関係は添付READMEでは不明。

## 実行条件

- Pythonのインメモリクライアントの例がある。クライアント・サーバーモードでは `chroma run --path /chroma_db_path` を使用する。OSとランタイムの最低バージョンは添付READMEでは不明。ライセンスはApache 2.0。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pip install chromadb` を実行する。
2. 次のPythonコードでコレクションを作成し、文書を登録して検索する。

```python
import chromadb
client = chromadb.Client()
collection = client.create_collection('all-my-documents')
collection.add(
    documents=['This is document1', 'This is document2'],
    metadatas=[{'source': 'notion'}, {'source': 'google-docs'}],
    ids=['doc1', 'doc2'],
)
results = collection.query(
    query_texts=['This is a query document'],
    n_results=2,
)
```

## 変更履歴

- 2026-12-22: 初回登録
