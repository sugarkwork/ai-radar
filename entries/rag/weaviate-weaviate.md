---
name: "Weaviate"
genre: "rag"
url: "https://github.com/weaviate/weaviate"
repo: "weaviate/weaviate"
license: "unknown"
stars: 17023
language: "Go"
created: "2016-03-30"
updated: "2026-12-24"
forks: 1461
open_issues: 945
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 1225321
archived: false
flags: ["unverified"]
risk_notes: "ライセンスはGitHub APIでunknown。READMEの提供部分ではライセンス条件を確認できないため、利用条件は別途確認が必要。README記載の性能・費用効果は公式の説明であり、独立した実測結果ではない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/AKhomssi/status/2137090605599617409"]
fetched_at: "2026-12-28T00:15:58.934083+00:00"
---

# Weaviate

## 出来ること

- オブジェクトとベクトルを保存し、ベクトル類似検索、キーワード検索、フィルタリング、RAG向け生成検索、再ランキングを単一のクエリインターフェースで扱うベクトルデータベース。ベクトルは対応する統合モデルでインポート時に生成するか、事前計算した埋め込みを直接登録できる。画像検索なども機能としてREADMEに記載されている。

## 目的・背景

- 意味検索、RAG、推薦、チャットボット、コンテンツ分類などのアプリケーションで、オブジェクトとベクトルを保存・検索するための基盤として紹介されている。

## 依存関係

- READMEのローカル例はDocker Compose、Weaviateコンテナ、Model2Vec推論コンテナ、Pythonクライアント（weaviate-client）を使用する。別の埋め込みモデルプロバイダーや事前計算済みベクトルも選択可能。

## 実行条件

- Dockerによるローカル起動例とWeaviate Cloudのクイックスタートが案内されている。READMEの例ではWeaviateイメージ1.36.0とPythonクライアントを使用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、WeaviateとModel2Vec推論サービスを定義したdocker-compose.ymlを用意し、`docker compose up -d`で起動する。`pip install -U weaviate-client`でPythonクライアントを入れ、ローカル接続後にコレクションを作成、データを登録して`near_text`クエリを実行する。

## 変更履歴

- 2026-12-28: 初回登録
