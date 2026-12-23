---
name: "Supra2.5-Pro-Instruct"
genre: "other"
url: "https://huggingface.co/SupraLabs/Supra2.5-Pro-Instruct"
model: "SupraLabs/Supra2.5-Pro-Instruct"
license: "apache-2.0"
flags: ["low-quality", "unverified"]
risk_notes: "モデルカードの例がAlbert Einsteinを「Albert Einthoven」と誤記し、重力装置や著作物などの誤った説明を含む。 モデルカードの例には、Albert Einsteinについて誤った情報を含む回答が掲載されている。品質や実用性は独立検証していない。配布者は安全性調整や選好最適化をしていないと記載している。"
downloads: 4920
likes: 53
created: "2026-11-16"
updated: "2026-11-16"
type: "model"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/ai_hakase_/status/2122677608437477376"]
fetched_at: "2026-12-23T02:06:04.478443+00:00"
---

# Supra2.5-Pro-Instruct

## 出来ること

- モデルカードでは、基本的なチャット、コーディング、数学、日常会話に使えると説明されている。これは配布者の説明であり、独立した性能評価ではない。

## 目的・背景

- Supra2.5-Pro-Baseを指示追従向けに調整したモデルと説明されている。配布者によれば、DeepSeek V4.1 Flash 1017をAPI経由で使って生成した約9,000件の会話データで2エポック微調整した。

## 収録ファイル

- Safetensors形式のモデルファイルと、F16・Q8_0・Q4_K_MのGGUFファイルがモデルリポジトリに掲載されている。

## 実行条件

- モデルカードはローカルでのチャット推論に対応すると説明し、Transformers、llama.cpp、Ollama、Docker Model Runner、Lemonade、SGLangなどの利用例を掲載している。特定の最低ハードウェア要件は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式モデルカードの例では、Transformersで `pipeline("text-generation", model="SupraLabs/Supra2.5-Pro-Instruct")` を使う方法や、GGUFをOllamaで `ollama run hf.co/SupraLabs/Supra2.5-Pro-Instruct:Q4_K_M` として起動する方法を案内している。依存関係や実行環境は選ぶランタイムの手順を参照。

## 変更履歴

- 2026-12-23: 初回登録
