---
name: "BotPsy-0.8B"
genre: "model-serving"
url: "https://huggingface.co/qvac/BotPsy-0.8B"
model: "qvac/BotPsy-0.8B"
license: "apache-2.0"
downloads: 2126
likes: 42
created: "2026-11-10"
updated: "2026-11-11"
flags: ["unverified"]
risk_notes: "作者は研究・教育用途を掲げ、高リスク用途や金銭・個人情報・健康などを扱う用途を意図していないと記載。言語評価とベンチマーク結果は作者報告で、日本語の対応は明記されていない。利用時はモデルカードと同梱ライセンス条件を確認すること。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/ai_hakase_/status/2121501642046546368"]
fetched_at: "2026-12-15T06:59:05+00:00"
---

# BotPsy-0.8B

## 出来ること

- 関数呼び出しとエージェントワークフロー向けの0.8Bパラメータ言語モデル。アプリから利用可能なツール一覧を受け取り、呼び出すツールと引数を出力し、アプリが実行した結果を受けて次の呼び出しを続ける構成。作者はカレンダー、メール、検索などの例と用途を挙げている。

## 目的・背景

- 小規模モデルで端末上のツール利用を行うことを目的に、Qwen3.5-0.8Bをベースとして4段階の後学習を実施したと作者が説明。モデルカードでは軽量ゆえに低～中難度向けとし、誤りがありうること、高リスク判断や金銭・個人情報・健康などを扱う用途には意図されていないと記載している。

## 収録ファイル

- このリポジトリはBF16のHugging Face Safetensors重みを収録。GGUFのBF16、Q8_0、Q4_K_Mは別リポジトリ qvac/BotPsy-0.8B-GGUFs にある。

## 実行条件

- モデルカードはTransformers、vLLM、llama.cppで利用できると説明。Transformersの例では transformers と accelerate を導入してモデルとプロセッサを読み込み、チャットテンプレートを適用して生成する。ツール利用では thinking mode を有効にする設定 enable_thinking=True を推奨し、作者の評価設定は temperature=0.3、top_p=0.95、top_k=20、presence_penalty=1.5。

対応言語: モデルカードによると英語を主に学習・評価し推奨。Multi-IFで中国語、フランス語、ヒンディー語、イタリア語、ポルトガル語、ロシア語、スペイン語も評価され、多くでは良好だがヒンディー語とロシア語は大幅に低い。（出典: https://huggingface.co/qvac/BotPsy-0.8B）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式モデルカードのTransformers例に従い、AutoProcessor.from_pretrained("qvac/BotPsy-0.8B") と AutoModelForCausalLM.from_pretrained("qvac/BotPsy-0.8B") で読み込み、processor.apply_chat_template(..., add_generation_prompt=True, tokenize=True, return_dict=True, return_tensors="pt") で入力を作成して model.generate(...) を実行する。チャットテンプレートには enable_thinking=True を指定する。ツール呼び出しの例とvLLM起動設定もモデルカードに掲載。記載は公式手順の要約で、こちらでは実行確認していない。

## 変更履歴

- 2026-12-15: 初回登録
