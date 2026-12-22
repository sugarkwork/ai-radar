---
name: "BORG NLP"
genre: "other"
url: "https://huggingface.co/racai/borg"
model: "racai/borg"
license: "apache-2.0"
downloads: 254
likes: 1
created: "2026-11-23"
updated: "2026-12-14"
flags: ["unverified"]
risk_notes: "日本語を含む個別言語の対応範囲や、各言語での実用性能は確認できていません。Hugging Face Transformers経由の利用では配布元コードを実行する trust_remote_code=True が必要とREADMEに記載されています。"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/arnaudmercier/status/2135008023235932308"]
fetched_at: "2026-12-21T16:21:23Z"
---

# BORG NLP

## 出来ること

- 配布元は、トークン化、文分割、複数語トークンの展開、品詞タグ付け、形態素解析、依存構造解析、レンマ化を行うPython NLPパイプラインと説明しています。自動言語識別とコードスイッチングにも対応するとしています。これらは作者の説明で、独立検証済みの性能を示すものではありません。

## 目的・背景

- 作者のREADMEによると、300以上のUniversal Dependencies treebankで学習した単一モデルを提供し、言語検出から解析までを扱うことを目的としています。論文はDeBERTa-v3-largeとparameter-efficient fine-tuningを用いた手法を説明しています。

## 収録ファイル

- Hugging FaceのモデルカードはTransformersから読み込む例と、公式 `borg-nlp` リポジトリへの案内を掲載しています。`borg.nlp` APIはコンポーネント別adapterを利用する構成としてREADMEに説明されています。

## 実行条件

- 公式READMEではPythonパッケージ `borg-nlp` のインストールを案内し、Transformers経由ではHubリポジトリの `requirements.txt` に記載された依存関係が必要としています。README記載の依存には `adapters`、`torch`、`protobuf`、`sentencepiece>=0.1.99` があります。Transformers経由では `trust_remote_code=True` を指定します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式READMEの基本例：
```python
from borg import nlp
pipeline = nlp()
sentences = pipeline("The cat sat on the mat.")
```
Transformers APIを使う場合は、モデルカード記載の例に従い `pipeline("feature-extraction", model="racai/borg", trust_remote_code=True)` とします。READMEは `trust_remote_code=True` がHub上のコードを実行すると明記し、利用前の確認を勧めています。

## 変更履歴

- 2026-12-22: 初回登録
