---
name: "Qdrant"
genre: "link-service"
url: "https://qdrant.tech/"
pricing: "freemium"
pricing_detail: "オープンソース版はApache License 2.0。Qdrant Cloudには恒常的なFree Tierがあり、単一ノード、0.5 vCPU、RAM 1 GB、ディスク4 GB。無料クラスターは1週間未使用で停止し、再有効化されない場合は4週間後に削除される。Standardは使用量ベース、Premiumは年間最低利用額を伴う契約。確認日: 2026-12-13。"
signup_required: "Qdrant Cloudの利用にはアカウントが必要。公式ガイドではFreeクラスターにカード不要と記載。ローカル版はDocker等で起動でき、アカウント登録は不要。"
flags: []
type: "link"
added: "2026-12-13"
first_seen: "2026-12-13"
risk_notes: ""
sources: ["https://x.com/hey_SpencerAI/status/2120249184079208732"]
fetched_at: "2026-12-13T03:41:32Z"
---

# Qdrant

## 目的

- ベクトル類似検索とベクトルデータベースを提供するサービス。埋め込みベクトルとペイロードを保存・検索・管理できる。公式リポジトリはセマンティック検索や類似検索などの用途を挙げている。

## 何ができるか

- 公式READMEでは、Dockerで `docker run -p 6333:6333 qdrant/qdrant` を実行してローカル起動し、クライアントから接続する例を掲載している。この例は認証なしで全ネットワークインターフェースに公開されるため、公式READMEは安全な本番構成ガイドの確認を案内している。Qdrant Cloudではクラスターを作成し、APIキーを使って接続する手順が公式ガイドにある。元投稿は推薦や大規模な類似検索を用途例として挙げている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 料金

- OSS版はApache License 2.0。Qdrant Cloudには恒常的なFree Tierがあり、単一ノード（0.5 vCPU、1 GB RAM、4 GBディスク）を提供する。無料クラスターはカード不要だが、1週間の未使用で停止し、4週間後に削除される。Standardはリソース使用量ベース、Premiumは年間最低利用額を伴う。

## 登録の要否

- ローカル版の利用にアカウント登録は不要。Qdrant Cloudのクラスター利用にはCloudアカウントが必要で、公式ガイドによるとFreeクラスターにはクレジットカード不要。

## 変更履歴

- 2026-12-13: 初回登録
