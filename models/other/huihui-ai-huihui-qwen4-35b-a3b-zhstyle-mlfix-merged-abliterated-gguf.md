---
name: "Huihui-Qwen4-35B-A3B-ZhStyle-MLFix-Merged-abliterated-GGUF"
genre: "other"
url: "https://huggingface.co/huihui-ai/Huihui-Qwen4-35B-A3B-ZhStyle-MLFix-Merged-abliterated-GGUF"
model: "huihui-ai/Huihui-Qwen4-35B-A3B-ZhStyle-MLFix-Merged-abliterated-GGUF"
license: "apache-2.0"
downloads: 30599
likes: 23
created: "2026-12-16"
updated: "2026-12-18"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "model"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/support_huihui/status/2133742453618549070"]
fetched_at: "2026-12-24T14:14:32.236832+00:00"
---

# Huihui-Qwen4-35B-A3B-ZhStyle-MLFix-Merged-abliterated-GGUF

## 出来ること

- 配布者は、ベースとなるhuihui-ai/Huihui-Qwen4-35B-A3B-ZhStyle-MLFix-Mergedにabliterationを施し、モデルの拒否応答を取り除くことを目的としたGGUF版と説明しています。これは配布者の説明であり、拒否応答の変化や生成品質を独立に確認した結果ではありません。

## 目的・背景

- モデルカードは、TransformerLensを使わない拒否抑制の粗いproof-of-concept実装と説明しています。安全フィルタリングが大幅に低減され、出力に敏感・不適切な内容が含まれる可能性があるという注意も配布者が記載しています。

## 収録ファイル

- Hugging FaceページではGGUF量子化版を案内し、Q4_K_Mは39 GB、Q8_0は60 GB、BF16は113 GBと表示しています。

## 実行条件

- モデルカードは最新のllama.cppを使用するよう案内し、Q4_K_Mの分割GGUFファイルを指定するllama-cliの例を掲載しています。ページではモデルサイズを56B params、アーキテクチャをqwen4expと表示しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカード掲載例：llama-cli -m huihui-ai/Huihui-Qwen4-35B-A3B-ZhStyle-MLFix-Merged-abliterated-GGUF/Q4_K_M/Qwen4-35B-A3B-ZhStyle-MLFix-Merged-Q4_K_M-00001-of-00002.gguf -c 262144。配布者は最新のllama.cppを使うよう案内しています。

## 変更履歴

- 2026-12-24: 初回登録
