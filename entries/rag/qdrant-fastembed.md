---
name: "FastEmbed"
genre: "rag"
url: "https://github.com/qdrant/fastembed"
repo: "qdrant/fastembed"
license: "Apache-2.0"
stars: 3402
language: "Python"
created: "2023-07-14"
updated: "2026-12-23"
forks: 372
open_issues: 201
commits_30d: 55
commit_cadence: "daily"
commits_90d: 100
size_kb: 4669
archived: false
flags: ["unverified"]
risk_notes: "投稿にある200文書を4.4秒で処理した結果、単文の約36ms、検索例の結果は投稿者の報告で、独立した実測としては確認していません。READMEの性能・精度に関する説明も、README記載の主張として扱います。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/EthanLinAI/status/2131746536828842392"]
fetched_at: "2026-12-27T08:45:23.194408+00:00"
---

# FastEmbed

## 出来ること

- テキストの密ベクトル・疎ベクトル埋め込み、ColBERT形式の遅延相互作用埋め込み、画像埋め込み、ColPaliのマルチモーダル埋め込み、クロスエンコーダーによる再ランキングの例がREADMEにあります。Qdrantとの連携例への案内もあります。

## 目的・背景

- Qdrantが提供・保守する、埋め込み生成用の軽量なPythonライブラリです。READMEはONNX Runtimeを使い、GPUやPyTorchの大きな依存を必須としない設計を説明しています。速度や精度に関する優位性はREADMEの説明であり、ここでは独立検証済みの結果として扱いません。

## 依存関係

- READMEはONNX Runtimeを利用すると説明し、インストール例として `pip install fastembed` と、GPU対応版の `pip install fastembed-gpu` を掲載しています。完全な依存一覧や各環境での追加条件は、添付READMEの範囲では確認できません。

## 実行条件

- Pythonから利用します。READMEの例では初回のモデル初期化時にモデルをダウンロードします。事前にキャッシュを用意すれば `local_files_only=True` で後続実行時のネットワーク取得を避けられ、必要ファイルがキャッシュにない場合は `ValueError` になると説明されています。GPUなしでの利用もREADMEに記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に沿って `pip install fastembed` を実行し、Pythonで `from fastembed import TextEmbedding`、`model = TextEmbedding(model_name="BAAI/bge-small-en-v1.5")`、`embeddings = list(model.embed(documents))` としてテキストをベクトル化します。例ではベクトル長を384としています。初回はモデルファイルの取得が発生します。

## 変更履歴

- 2026-12-27: 初回登録
