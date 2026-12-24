---
name: "pymilvus Compromised on PyPI: Version 3.0.6 Ships a Credential Stealer Through the Project's Own Release Pipeline"
genre: "article"
url: "https://www.stepsecurity.io/blog/pymilvus-compromised-pypi-3-0-6-credential-stealer"
published: "2026-12-22"
flags: ["unverified"]
risk_notes: "記事はStepSecurityによる分析・調査結果を記載している。配布コードが資格情報を外部送信した実例は確認されておらず、記事とPyMilvusのセキュリティ報告はいずれも、配布されたコードは送信前に失敗したとしている。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/TiagerBao/status/2135722357839004130"]
fetched_at: "2026-12-24T04:15:12.201659+00:00"
---

# pymilvus Compromised on PyPI: Version 3.0.6 Ships a Credential Stealer Through the Project's Own Release Pipeline

## テーマ

- pymilvus 3.0.6のPyPI侵害と、プロジェクトのリリース経路を通じた悪意あるコードの混入。

## 著者の主張

- StepSecurityのSai Likhithは、3.0.6に環境変数やクラウド、Git、シェル、AIコーディングツールの認証情報を収集しようとするコードが含まれ、`import pymilvus`時に動く設計だったと報告。sre-ci-robotによるmasterへの直接push後、プロジェクトの公開ワークフローからPyPIへ配布されたと説明している。著者の分析では、配布されたコードは2つの不具合でネットワーク送信前に停止する。記事には、対象バージョンの確認、lockfile・コンテナ・内部ミラーの検索、問題版の除去、環境再構築、関連資格情報のローテーションなどの手順がある。

## 裏取り・注意点

- PyMilvus公式リポジトリのセキュリティ報告は、PyPIの3.0.6とTestPyPIの3.1.0rc122に影響するコードがあったこと、当該コードは送信前に失敗すること、問題版の削除と公開承認設定の変更を報告している。これは記事の主要な記述と整合する。一方、データ窃取の成功は確認されていない。記事は著者による調査・分析として扱い、独立した実機検証済みの効果とはみなさない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文と公開日: https://www.stepsecurity.io/blog/pymilvus-compromised-pypi-3-0-6-credential-stealer
PyMilvus公式リポジトリのセキュリティ報告: https://github.com/milvus-io/pymilvus/issues/4037

## 変更履歴

- 2026-12-24: 初回登録
