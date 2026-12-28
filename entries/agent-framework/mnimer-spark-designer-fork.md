---
name: "Apache Spark / Managed Spark Pipeline Builder"
genre: "agent-framework"
url: "https://github.com/mnimer/spark-designer-fork"
repo: "mnimer/spark-designer-fork"
license: "Apache-2.0"
stars: 5
language: "TypeScript"
created: "2026-11-22"
updated: "2026-11-22"
forks: 1
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 45
size_kb: 4126
archived: false
flags: []
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
risk_notes: ""
sources: ["https://x.com/studio_yebisu/status/2137344639103635863"]
fetched_at: "2026-12-28T05:07:08.875989+00:00"
---

# Apache Spark / Managed Spark Pipeline Builder

## 出来ること

- READMEによると、VS Code内の対話型キャンバスでApache SparkのDAGを設計し、検証、コード生成、実行ができます。Imperative PySparkとSpark Declarative Pipelines（SDP）の2方式が説明され、ソース40種・処理33種・出力38種のカタログ、ローカルやGoogle Cloud Dataproc向けのランナー、サンプルパイプラインが記載されています。機能・対応範囲はREADMEの説明で、独立した動作確認はしていません。

## 目的・背景

- Apache SparkおよびGoogle Cloud Managed Spark向けのパイプラインを、`.spark` YAMLキャンバスから設計・生成・実行するVS Code拡張としてREADMEに紹介されています。

## 依存関係

- README記載の実行・生成条件には、VS Code 1.74以降、Imperative向けApache Spark 4.0以降、SDP向けSpark 4.2以降があります。生成コードではGeminiモデルの利用が説明され、READMEは`@google/genai`によるモデル検出、Vertex AIまたはGemini Developer APIの確認、認証情報やネットワークがない場合のオフライン既定モデルへのフォールバックを記載しています。

## 実行条件

- READMEによると、対象はローカルPySpark／Spark Connect、Google Cloud Dataproc Cluster、Serverless for Apache Sparkです。Imperativeのローカルランナーは`.venv`、Eclipse Temurin JDK 21、Central Ivyのブートストラップを使うと説明されています。各方式で対応するSparkバージョンとランタイムが異なるため、READMEのバージョン表を確認してください。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の範囲では、VS Codeで`.spark`ファイルを作成し、ImperativeまたはSDPの方式を選択してキャンバス上でノードを接続します。READMEはキャンバスの検証、コード生成、ローカルまたはDataproc／Serverless向けランナーを案内しています。具体的なインストール手順は提示されたREADME抜粋では確認できません。

## 変更履歴

- 2026-12-28: 初回登録
