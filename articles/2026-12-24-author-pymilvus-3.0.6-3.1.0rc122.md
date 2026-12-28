---
name: "PyMilvus 3.0.6／3.1.0rc122 サプライチェーンインシデントのセキュリティ勧告"
genre: "article"
url: "https://milvus.io/blog/pymilvus-3-0-6-security-advisory.md"
published: "2026-12-24"
flags: ["unverified"]
risk_notes: "影響版が読み込み時に認証情報等を読み取ろうとしたが、送信には失敗したという説明はMilvusの調査結果であり、独立サンドボックス試験も同じ結論と記事は報告している。個々の利用環境への影響は記事だけでは判定できない。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/ueo0j/status/2137362850893255060"]
fetched_at: "2026-12-28T03:41:23.923934+00:00"
---

# PyMilvus 3.0.6／3.1.0rc122 サプライチェーンインシデントのセキュリティ勧告

## テーマ

- PyMilvus 3.0.6、3.1.0rc122、および2026年12月22日07:06〜07:25 UTCのmasterブランチからのソースインストールに関するサプライチェーンインシデントと対処手順。

## 著者の主張

- Milvusは、対象版をインストールした場合はPyMilvus 3.0.7へ更新し、影響を受けた環境を再構築するよう勧告している。確認には `python -m pip show pymilvus` を使い、対象版のimportは実行しない。lockfile、コンテナイメージ、ビルドパイプラインも確認し、残存コピーを除去してキャッシュや内部ミラーを整理する。対象版をimportした、または不明な場合は、その環境からアクセス可能だった認証情報を予防的にローテーションする。

## 裏取り・注意点

- 影響版はPyPI上の `pymilvus==3.0.6`、TestPyPI上の `pymilvus==3.1.0rc122`、および指定時間帯のmasterソースインストール。記事はMilvusサーバー3.0.6や他のPyMilvusリリース、Java・Go・Node.js SDKは影響対象外としている。データ送信成功の証拠は見つかっていないとの記述はMilvusの調査報告であり、記事が紹介するUpwindの独立サンドボックス試験も同じ結論。これは読者環境での個別調査や実機検証を意味しない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [Milvus公式セキュリティ勧告](https://milvus.io/blog/pymilvus-3-0-6-security-advisory.md)（2026-12-24公開）。

## 変更履歴

- 2026-12-28: 初回登録
