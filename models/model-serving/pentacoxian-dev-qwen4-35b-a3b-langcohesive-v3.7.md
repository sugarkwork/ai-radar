---
name: "Qwen4-35B-A3B-LangCohesive-v3.7"
genre: "model-serving"
url: "https://huggingface.co/pentacoxian-dev/Qwen4-35B-A3B-LangCohesive-v3.7"
model: "pentacoxian-dev/Qwen4-35B-A3B-LangCohesive-v3.7"
license: "apache-2.0"
downloads: 116
likes: 2
created: "2026-12-07"
updated: "2026-12-07"
flags: ["unverified"]
risk_notes: "カード記載の評価・改善結果は作者の報告で、独立した再現確認はしていない。長い英語のシステムプロンプトでは内部の<think>が英語になる場合があり、英単語を含む短い入力では回答言語が不安定になり得るとカードに記載。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/pentacoxian_dev/status/2129913373303390502"]
fetched_at: "2026-12-15T07:33:20Z"
---

# Qwen4-35B-A3B-LangCohesive-v3.7

## 出来ること

- 言語混在の抑制を目的として、Qwen4-35B-A3Bの重みを編集した派生モデル。モデルカードは、入力言語に沿った回答や長い多ターン会話での言語一貫性を狙った変更と説明している。改善値や評価結果はカードに記載された作者の報告。

## 目的・背景

- 作者は、長い英語のシステムプロンプトや思考トレースの後に短い日本語入力を与えた場合などに起きる回答言語の混在を抑えるため、低ランクの重み編集を施したと説明している。

## 収録ファイル

- モデルカードによるとBF16のSafetensors配布で、派生GGUFリポジトリも案内されている。BF16版は33シャード中29シャードがベースモデルと同一と記載。ライセンス表記はApache 2.0。

## 実行条件

- カードのTransformers手順はPyTorch、Transformers、Accelerate、tiktokenを使用し、トークナイザーとモデルの読み込みにtrust_remote_code=Trueを指定する。BF16で読み込み、device_map="auto"を設定する例。必要なGPUメモリなどの一般的な実行条件は、この手順だけでは確定しない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードのQuickstartに従い、AutoTokenizer.from_pretrained(model_id, trust_remote_code=True)とAutoModelForCausalLM.from_pretrained(model_id, torch_dtype=torch.bfloat16, device_map="auto", trust_remote_code=True)で読み込む。会話メッセージをtokenizer.apply_chat_templateに渡し、reasoning_effortを指定してからmodel.generateで生成する。Thinking Modeの推奨値はtemperature=1.0、top_p=0.95、top_k=20。非Thinking Modeではtemperature=0.7、top_p=0.80、top_k=20を推奨。

## 変更履歴

- 2026-12-15: 初回登録
