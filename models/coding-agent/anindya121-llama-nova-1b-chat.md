---
name: "Nova-1B"
genre: "coding-agent"
url: "https://huggingface.co/Anindya121/Llama-Nova-1B-Chat"
model: "Anindya121/Llama-Nova-1B-Chat"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "Hugging Faceの指定モデルページは取得できず、同ページのモデルカード本文と配布ファイルを直接確認できていない。READMEでは4,096トークンのコンテキスト上限、Python 3.10以上、Transformers・Accelerate・PyTorchを案内している。日本語対応は確認できない。評価値は作者の評価コードと条件による報告で、独立検証ではない。"
downloads: 95
likes: 5
created: "2026-12-23"
updated: "2026-12-24"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/crazyMLguy/status/2136687930077008347"]
fetched_at: "2026-12-26T14:55:40.283577+00:00"
---

# Nova-1B

## 出来ること

- 作者のREADMEでは、コード生成と英語チャット向けの言語モデルとして説明されている。TransformersのAutoTokenizerとAutoModelForCausalLMで読み込み、チャット形式の入力を生成に渡す例が掲載されている。README記載の評価では、公開版のHumanEvalは18.3%（30/164）、MBPPは34.2%（88/257）、GSM8Kは10.8%（142/1,319）。作者は、事実や説明、数学、長いコードなどで誤りが出ると記載している。

## 目的・背景

- 作者がKaggleとGoogle Colabの無料GPU・TPUを使ってゼロから開発した学習用プロジェクト。READMEによれば、独自のトークナイザー、データ処理パイプライン、JAX製モデル・トレーナーを用意し、事前学習後にコード・チャット等のデータで調整した。作者は大規模モデルとの競争を目的としないと説明している。

## 収録ファイル

- GitHubリポジトリにはモデル・学習処理のsrc、学習段階の説明docs、notebooks、tokenizer、examples、testsがあるとREADMEに記載。モデル重みは指定されたHugging Faceページで配布されると案内されているが、そのページの内容は今回取得できていない。

## 実行条件

- READMEの案内はPython 3.10以上、transformers>=4.56、accelerate、torch。GPU推奨だがCPUでも遅く動作すると作者は記載している。モデルの入力と出力を含むコンテキスト上限は4,096トークン。

対応言語: 作者READMEはモデルをコードと英語チャット向けと説明。コード生成の対応言語一覧や、英語以外の自然言語対応は明示されていない。（出典: https://github.com/Rover1218/nova-1b）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- READMEの例では、AutoTokenizer.from_pretrainedとAutoModelForCausalLM.from_pretrainedで指定モデルを読み込み、roleとcontentを持つメッセージをapply_chat_templateに渡して入力を作り、model.generateで出力する。コード例ではdevice_map="auto"、max_new_tokens=400、do_sample=Falseを指定している。実際の実行確認はしていない。

## 変更履歴

- 2026-12-26: 初回登録
