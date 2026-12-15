---
name: "HauhauCS/Gemma-4-E4B-Uncensored-HauhauCS-Aggressive"
genre: "model-serving"
url: "https://huggingface.co/HauhauCS/Gemma-4-E4B-Uncensored-HauhauCS-Aggressive"
model: "HauhauCS/Gemma-4-E4B-Uncensored-HauhauCS-Aggressive"
license: "gemma"
downloads: 624235
likes: 1722
created: "2026-04-02"
updated: "2026-04-06"
flags: ["unverified"]
risk_notes: "「0/465 Refusals」は配布者の自己申告で、評価条件や独立検証は確認できない。ページ本文は4B parametersと記す一方、Hugging Faceのモデル情報表示は8B paramsとしており、パラメータ数の表示に食い違いがある。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/NFT_Chen/status/2121315359525617857"]
fetched_at: "2026-12-15T07:09:31.292563+00:00"
---

# HauhauCS/Gemma-4-E4B-Uncensored-HauhauCS-Aggressive

## 出来ること

- Gemma 4 E4B-ITを基にしたGGUF形式のモデルとして配布され、複数の量子化ファイルが掲載されている。配布者は拒否応答を抑えた「Aggressive」版と説明し、「0/465 Refusals」と記載しているが、これは配布者の報告であり、独立した性能確認ではない。

## 目的・背景

- 配布者は、元モデルの能力を保ちつつ拒否応答を減らすことを目的にしたモデルと説明している。効果に関する説明は配布者の主張。

## 収録ファイル

- モデルカードにはQ2_K_P、Q3_K_M、IQ4_XS、Q4_K_M、Q4_K_P、Q5_K_M、Q5_K_P、Q6_K、Q6_K_P、Q8_0、Q8_K_P等のGGUF量子化バリエーションが記載されている。画像・音声利用には別途mmprojファイルが必要と配布者が案内している。

## 実行条件

- 配布者はllama.cpp、LM Studio、Jan、koboldcppなどのGGUF対応ランタイムで利用できると説明している。llama.cppのチャットテンプレート処理には--jinjaを使う例があり、画像・音声機能にはmmprojファイルが必要との記載がある。必要なハードウェアや各ランタイムの対応状況は個別に確認が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布者掲載のllama.cpp起動例（テキストのみ）：`llama-cli -m Gemma-4-E4B-Uncensored-HauhauCS-Aggressive-Q4_K_M.gguf --jinja -c 8192 -ngl 99`。画像・音声用の例では`--mmproj mmproj-Gemma-4-E4B-Uncensored-HauhauCS-Aggressive-f16.gguf`を追加する。コマンドはモデルカード記載の手順で、実環境での動作は確認していない。

## 変更履歴

- 2026-12-15: 初回登録
