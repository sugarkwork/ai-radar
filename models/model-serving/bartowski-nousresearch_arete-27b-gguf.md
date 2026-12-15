---
name: "NousResearch Arete-27B GGUF"
genre: "model-serving"
url: "https://huggingface.co/bartowski/NousResearch_Arete-27B-GGUF"
model: "bartowski/NousResearch_Arete-27B-GGUF"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "RTX 3060での158Kコンテキスト、KVキャッシュ設定、速度の投稿記載は、この配布リポジトリや元モデルの公式カードでは確認できず、未検証。作者の評価値は作者自身の評価条件による報告で、独立評価としては扱わない。"
downloads: 45634
likes: 59
created: "2026-11-06"
updated: "2026-11-06"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/ai_hakase_/status/2120079722675593675"]
fetched_at: "2026-12-15T08:33:25Z"
---

# NousResearch Arete-27B GGUF

## 出来ること

- Arete-27BのGGUF量子化ファイルを配布するリポジトリ。READMEにはllama.cppやOllamaなどを使う例がある。モデルの用途と評価はNous Researchの元モデルカードに記載されている作者側の説明・報告。

## 目的・背景

- Nous Researchのモデルカードによると、Arete-27BはQwen3.8-27Bを教師ありファインチューニング（SFT）した27Bモデル。一般的な支援・エージェント作業や、事後学習がモデルの価値観・挙動に与える影響の研究を用途として挙げている。評価値は同組織の評価報告である。

## 収録ファイル

- README掲載の量子化形式はIQ2_XXSからQ8_0、BF16まで。例としてIQ2_XSは8.85 GB、Q4_K_Mは17.2 GB、Q8_0は28.67 GB、BF16は53.81 GB。ファイルの容量はREADME記載値。

## 実行条件

- READMEはllama.cpp、vLLM、Ollama等での利用例を掲載している。必要メモリは量子化ファイル、コンテキスト長、実行設定に依存する。RTX 3060での158Kコンテキストや記載速度は、確認した一次資料では裏付けられない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- READMEの例: `llama serve -hf bartowski/NousResearch_Arete-27B-GGUF:Q4_K_M` でllama.cppサーバーを起動する。また `ollama run hf.co/bartowski/NousResearch_Arete-27B-GGUF:Q4_K_M` の例も掲載されている。手順はREADME記載のもので、実環境での動作は未検証。

## 変更履歴

- 2026-12-15: 初回登録
