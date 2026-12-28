---
name: "Qwen4-35B-A3B-Cyber-GGUF"
genre: "model-serving"
url: "https://huggingface.co/sergiogmn/Qwen4-35B-A3B-Cyber-GGUF"
license: "apache-2.0"
flags: ["prompt-injection", "unverified"]
risk_notes: "配布者のモデルカードは、外部Q4_K_M評価952件で、未対策時のプロンプトインジェクション追従率がベースモデルの4.6%から18.4%に上がったと報告している。独立評価としては確認していない。 配布者は、技術セキュリティや攻撃的サイバー関連のプロンプトに対する拒否を意図的に減らし、未信頼のツール出力に含まれる指示へ追従しやすくなると説明している。無防備なエージェント構成での利用には注意が必要。性能・安全性の独立検証は確認していない。必要な実行環境は利用する量子化形式と推論エンジンに依存し、この配布ページから一律の要件は確認できない。"
model: "sergiogmn/Qwen4-35B-A3B-Cyber-GGUF"
downloads: 3150145
likes: 747
created: "2026-12-07"
updated: "2026-12-18"
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/ai_hakase_/status/2130846475118584288"]
fetched_at: "2026-12-28T08:06:51.932456+00:00"
---

# Qwen4-35B-A3B-Cyber-GGUF

## 出来ること

- 配布者は、許可を得たサイバーセキュリティ研究、レッドチーム、脆弱性分析、CTI業務を想定したモデルと説明している。GGUF配布ページにはllama.cpp、vLLM、Ollamaなどを使う例がある。

## 目的・背景

- Qwen4-35B-A3Bを基に、技術セキュリティや攻撃的サイバー関連のプロンプトに対する拒否を減らしたと配布者が説明している。配布者は、未信頼のツール出力を扱う場合、入力境界の明示などの対策を勧めている。

## 収録ファイル

- モデルカードにはQ3_K_M、IQ4_XS、Q4_K_M、Q5_K_M、Q6_K、Q8_0のGGUF、12 GBカード向けとして説明されるGSQ-RCO IQ2_S／IQ3_XXS、74 MBのGGUF LoRA、imatrix、vision projectorが記載されている。

## 実行条件

- 配布ページは複数の推論ソフトでの利用例を示すが、全ファイルに共通するハードウェア要件は確認できない。必要メモリ等は選ぶファイルと推論エンジンに依存する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布ページの例では、llama.cppで `llama serve -hf sergiogmn/Qwen4-35B-A3B-Cyber-GGUF:Q4_K_M` を実行してローカルサーバーを起動できる。コマンド例は配布者の記載であり、この環境での動作確認はしていない。

## 変更履歴

- 2026-12-28: 初回登録
