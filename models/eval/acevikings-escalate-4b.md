---
name: "Escalate-4B"
genre: "eval"
url: "https://huggingface.co/AceVikings/Escalate-4B"
model: "AceVikings/Escalate-4B"
license: "apache-2.0"
downloads: 72
likes: 0
created: "2026-12-14"
updated: "2026-12-14"
flags: ["unverified"]
risk_notes: "評価はheld-outの検証可能な数学・コード・論理タスクに限られ、自由形式チャットでのルーティングは未測定。confidenceはこのタスク分布に基づき、誤答リスクを減らすが除去しない。ルーティング表の強いモデルにはQwen3-32Bの保存済み回答を使用した例示評価であり、一般の実運用での費用削減を示すものではない。"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/rS_alonewolf/status/2132617129342189814"]
fetched_at: "2026-12-26T12:35:26+00:00"
---

# Escalate-4B

## 出来ること

- 短い推論の後にanswer、confidence、decision（answerまたはescalate）をJSON形式で返す。escalateは、より強いモデルへ引き継ぐ判断を表す。引き継ぎ先のモデルは利用側で選ぶ。

## 目的・背景

- Qwen3-4B-Instruct-2507を微調整し、自身の測定済みpass rateに基づくconfidenceを出して、回答を続けるか上位モデルへ引き継ぐかを判定する設計。モデルカード記載のheld-out test families・greedy decoding・split A/B/C平均では、全回答時のlocal accuracyはベースモデル0.713、Escalate-4B 0.712、自信度上位75%のみ回答時のselective accuracyは0.751から0.825。作者の評価結果であり、独立実測ではない。

## 収録ファイル

- Hugging Face上のSafetensors形式のモデル。モデルカード記載のサイズは4B params、tensor typeはBF16。

## 実行条件

- モデルカードにはTransformers、vLLM、SGLang、Docker Model Runnerでの利用例がある。Transformers例ではtransformersとaccelerateを使い、チャットテンプレートで入力して生成する。vLLM例ではpipでvLLMを導入してserveする。必要VRAMや最低ハードウェア要件はモデルカードに記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- チャットテンプレートを使い、タスクをuserメッセージとして入力する。データセットのpromptにある指示形式で終え、返信末尾のJSONオブジェクトを解析する。

## 変更履歴

- 2026-12-26: 初回登録
