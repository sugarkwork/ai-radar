---
name: "Reason over time-series data with OpenTSLM on Amazon SageMaker JumpStart"
genre: "article"
url: "https://aws.amazon.com/blogs/machine-learning/reason-over-time-series-data-with-opentslm-on-amazon-sagemaker-jumpstart/"
published: "2026-11-17"
flags: []
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/junya108/status/2122812072534892565"]
fetched_at: "2026-12-23T07:52:47.969984+00:00"
---

# Reason over time-series data with OpenTSLM on Amazon SageMaker JumpStart

## テーマ

- OpenTSLM-Flamingo Gemma 3 4BをSageMaker JumpStartに配置し、数値の時系列と文章を入力して状態を説明させる方法。TimeNet経由のARFBenchを使った追加学習も扱う。

## 著者の主張

- AWS記事はNexthinkのIT支援例を紹介し、端末のCPU、メモリ、ディスクなどの測定値とイベント情報から状態の説明や確認手順を生成する構成を示す。著者によればデプロイ試験には約6分を要した。独立した性能測定ではない。

## 裏取り・注意点

- 記事の手順ではAWSアカウント、SageMaker実行ロール、GPUインスタンスの利用枠が必要。既定のml.g6.2xlargeはGPUメモリ24 GB。モデルのGemma利用規約を確認して同意し、StudioのJumpStartから配置するかSDK v3のModelBuilderを使う。追加学習には別途ml.g7e.2xlargeの学習利用枠が必要とされる。代表例で追加学習前後を比較し、学習に使っていない例で評価する。エンドポイントは削除まで課金が続く。実機での実用性・再現性は未検証。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- AWS公式 Machine Learning Blog。2026年11月17日公開。著者はMartin Maritschほか。デプロイ手順、前提条件、モデル構成、評価方法、削除手順は本文を参照。https://aws.amazon.com/blogs/machine-learning/reason-over-time-series-data-with-opentslm-on-amazon-sagemaker-jumpstart/

## 変更履歴

- 2026-12-23: 初回登録
