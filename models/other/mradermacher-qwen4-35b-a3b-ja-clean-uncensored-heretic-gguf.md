---
name: "Qwen4-35B-A3B-ja-clean-Uncensored-Heretic-GGUF"
genre: "other"
url: "https://huggingface.co/mradermacher/Qwen4-35B-A3B-ja-clean-Uncensored-Heretic-GGUF"
model: "mradermacher/Qwen4-35B-A3B-ja-clean-Uncensored-Heretic-GGUF"
license: "apache-2.0"
downloads: 7224
likes: 4
created: "2026-12-13"
updated: "2026-12-13"
flags: ["malicious", "unverified"]
risk_notes: "OS-Softwareのモデルカードは安全調整の大幅な低減と、有害・不正確・偏った・攻撃的な出力の可能性上昇を明記し、研究・実験用途に限定するよう案内している。https://huggingface.co/OS-Software/Qwen4-35B-A3B-ja-clean-Uncensored-Heretic-GGUF 回答拒否率・MMLU・HumanEval・日本語への他言語混入率とテンソル編集の説明はOS-Software版の評価・説明であり、この配布ページのGGUF量子化版で同一条件の再検証が行われたかは確認できない。mradermacherページ掲載の量子化形式・サイズはOS-Software版と異なる。配布者は上流のモデルについて安全調整が大幅に低減され、有害・不正確・偏った出力の可能性が高まると記載している。"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/rS_alonewolf/status/2132502121614352691"]
fetched_at: "2026-12-26T14:58:16Z"
---

# Qwen4-35B-A3B-ja-clean-Uncensored-Heretic-GGUF

## 出来ること

- Qwen4-35B-A3B-ja-cleanを基にした日本語向けGGUF量子化モデルをローカル推論などで利用できる。モデルカードにはQ2_KからQ8_0までの量子化ファイルとmmproj補助ファイルが掲載されている。配布者はQ4_K_SとQ4_K_Mを推奨としている。

## 目的・背景

- 配布者の説明では、OS-Software/Qwen4-35B-A3B-ja-clean-Uncensored-Hereticの静的量子化版。性能・編集に関する詳しい記載は上流のOS-Software版のモデルカードにあり、そこでは44個の2D projection tensorを編集し、出力層と40個のルーティング専門家を変更していないと説明している。これらの評価値は上流版についての作者報告で、この配布版固有の独立評価とは確認できない。

## 収録ファイル

- GGUF量子化ファイルはQ2_K、Q3_K_S/M/L、IQ4_XS、Q4_K_S/M、Q5_K_S/M、Q6_K、Q8_0。ページ記載サイズは約25.7〜60.4 GB。mmproj-Q8_0およびmmproj-f16も掲載。複数ファイルに分割されたモデルは、モデルカード記載のllama.cpp手順では先頭の「-00001-of-00002.gguf」ファイルを指定する。

## 実行条件

- モデルカードはllama.cppの利用例として「llama serve -hf mradermacher/Qwen4-35B-A3B-ja-clean-Uncensored-Heretic-GGUF:Q4_K_M」を示す。ハードウェア要件の具体値は記載されていない。量子化ファイルのサイズは約25.7〜60.4 GBで、実際の推論には追加メモリも必要になりうるが、必要量は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカード掲載例: `llama serve -hf mradermacher/Qwen4-35B-A3B-ja-clean-Uncensored-Heretic-GGUF:Q4_K_M`。OpenClawと接続する例も記載されている。量子化ファイルの分割・利用方法はカード内のllama.cpp向け案内を参照。

## 変更履歴

- 2026-12-26: 初回登録
