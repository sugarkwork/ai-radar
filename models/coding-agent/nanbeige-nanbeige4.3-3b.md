---
name: "Nanbeige4.3-3B"
genre: "coding-agent"
url: "https://huggingface.co/Nanbeige/Nanbeige4.3-3B"
model: "Nanbeige/Nanbeige4.3-3B"
license: "apache-2.0"
downloads: 30255
likes: 1841
created: "2026-12-08"
updated: "2026-12-23"
flags: ["unverified"]
risk_notes: "投稿者が述べるRedmi K70での21.56 tok/s、Adreno 740向け再配置、KV修正、Androidアプリ、出力の逐字バイト一致は、確認した公式モデル資料に記載がなく独立確認もできていない。公式READMEの標準実行例はTransformers、SGLang、vLLM向けで、当該端末向け実装条件は不明。"
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/mingzi206/status/2131021307039170849"]
fetched_at: "2026-12-28T00:54:51.999114+00:00"
---

# Nanbeige4.3-3B

## 出来ること

- Nanbeige公式資料では、コーディング、ツール利用、オフィス業務、深い調査、推論を扱う3B非埋め込みパラメータのエージェント向けモデルと説明されている。thinkingの有効・無効、複数ターンでのthinking保持、ツール呼び出し形式を設定できる。Transformers、SGLang、vLLMでの実行例がある。

## 目的・背景

- Nanbeige4.2-3Bを基にしたLooped Transformerモデル。公式資料はOn-Policy Distillationを学習手法として説明し、41ベンチマークなどの評価結果を掲載している。これらは配布者による評価報告であり、Redmi K70上の実行性能を示すものではない。

## 収録ファイル

- 公式モデルページにはモデルファイルとREADMEが掲載されている。GGUF形式およびllama.cpp、Ollama、LM Studio向けの量子化モデルとローカル実行手順は、別のNanbeige4.3-3B-GGUFリポジトリを参照するようREADMEに案内がある。

## 実行条件

- 公式READMEにはTransformers、SGLang、vLLMでの利用例がある。最大コンテキスト長は512Kと記載。必要な計算資源やRedmi K70での対応条件は、このモデルページの記載からは確定できない。

対応言語: モデルカードのメタデータには英語（en）と中国語（zh）が記載されている。メタデータ記載だけから他言語の対応可否は判断できない。（出典: https://huggingface.co/Nanbeige/Nanbeige4.3-3B/blob/main/README.md）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- READMEのQuickstartにTransformers、SGLang、vLLMの手順がある。chat templateのenable_thinkingは既定でTrue、Falseにすると明示的な推論トレースを省く設定。ツール利用ではtool_call_format="xml"を推奨し、jsonも利用可能と記載されている。

## 変更履歴

- 2026-12-28: 初回登録
