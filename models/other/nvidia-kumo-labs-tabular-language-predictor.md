---
name: "NVIDIA Kumo Labs Tabular Language Predictor (TLP)"
genre: "other"
url: "https://huggingface.co/nvidia/Kumo-Labs-Tabular-Language-Predictor"
model: "nvidia/Kumo-Labs-Tabular-Language-Predictor"
license: "openmdw-1.1"
downloads: 2117
likes: 27
created: "2026-11-11"
updated: "2026-12-08"
flags: ["unverified"]
risk_notes: "ベンチマーク値はNVIDIAの評価報告で、独立実測ではありません。公式資料で確認できる性能主張は、31データセットの評価で少数のラベル付き行を使う条件におけるAUROCの最大22%改善（TFM比）と、LLMが動作する最大コンテキスト条件での最大15倍の推論速度です。約71,000行はNVIDIA公式紹介記事のタイミング試験の説明であり、一般的な処理上限を示す値ではありません。"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/rS_alonewolf/status/2133041936466325829"]
fetched_at: "2026-12-26T05:36:34Z"
---

# NVIDIA Kumo Labs Tabular Language Predictor (TLP)

## 出来ること

- ラベル付きの表データと任意の自然言語コンテキストを使い、クエリ行ごとに分類確率を出力する。数値・カテゴリ列に対応し、目的列はカテゴリ列1つ、最大10クラス。表・タスク・列・クラスの説明や、クエリ行ごとのテキストも加えられる。

## 目的・背景

- 表のラベル付き例をTabular In-Context Encoderで表現し、学習済みプロジェクタでsoft tokenに変換してLLMへ渡す構成。LLMはその表現と自然言語コンテキストを使ってクラス確率を出す。評価値はNVIDIAが報告したベンチマーク結果で、利用者のデータに対する精度を保証しない。

## 収録ファイル

- NVIDIAのHugging Faceモデルページでモデル重みを配布。推論はNVIDIAのstructured-data-modelsライブラリから実行する。タブular checkpointはOpenMDW 1.1、言語モデルとtokenizerはNVIDIA Nemotron Open Model Licenseの対象とモデルカードに記載。

## 実行条件

- 公式インストールガイドではPython 3.11以降、PyTorch 2.7以降。CPUは小規模な例で利用でき、大きな表や大規模モデルにはNVIDIA GPUを推奨。推論ガイドの依存関係はstructured-data-models、transformers、accelerateで、kernelsはGPU推論を高速化する任意依存。重みの初回取得にはネットワークが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式ガイドに従い、pandasの表をsdm.TableTensor.from_pandasで読み込み、目的列をcategoricalとして指定する。sdm.models.KumoLabsTLPを作成し、x_contextとy_contextにラベル付き行、x_queryに予測対象行を渡して確率を得る。description、column_descriptions、class_descriptionsで表・列・クラスの意味を渡せる。複数行はfit後にpredictをバッチで呼び出せる。

## 変更履歴

- 2026-12-26: 初回登録
