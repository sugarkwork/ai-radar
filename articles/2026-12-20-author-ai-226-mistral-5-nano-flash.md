---
name: "生成AI研究室(226)：Mistral 5 Nano / Flashの仕様・評価・ローカル実行条件"
genre: "article"
url: "https://make-profit.net/2026/12/18/genai-lab-226-mistral-5-nano-flash-nemochonk-preview-dec-17-nano-95b-a7b-mxfp4-63gb-1m-context-image-input-flash-422b-a24b-258gb-aa-intelligence-index-35-7-40-4-nvidia-nemotron-coalition-mistral-5-eco/"
published: "2026-12-20"
flags: ["unverified"]
risk_notes: "GGUFの各量子化サイズ、専用llama.cppフォークの要件、記事記載の16GB×2+64GB環境での実行条件は、今回確認したMistral一次資料では裏付けていない。記事も手元での実測は未実施としているため、これらは記事著者の記述として扱う。評価値も記事が参照するモデルカード記載値であり、独立した再測定ではない。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/Phantom_202601/status/2133770821848248448"]
fetched_at: "2026-12-24T12:42:06.636730+00:00"
---

# 生成AI研究室(226)：Mistral 5 Nano / Flashの仕様・評価・ローカル実行条件

## テーマ

- Mistral 5 Nano / Flash（NemoChonk Preview）のモデル仕様、評価値、ライセンス条件、GGUFとllama.cppの状況、および著者が想定するローカル実行条件をまとめた記事。

## 著者の主張

- 記事はNanoを95.2B総・6.7B活性のMoE、Flashを422.1B総・24.1B活性のMoEとして紹介し、両モデルの1Mトークン文脈、画像入力、モデルカード記載の評価値とライセンス条件を整理している。またGGUFの量子化サイズと専用llama.cppフォークの必要性、16GB GPU 2枚と64GBメモリ環境での実行条件を記載する。これらのローカル実行関連情報は記事著者の報告で、記事中でも自身の環境では未実測としている。

## 裏取り・注意点

- Mistral公式発表はNanoを95B（7B活性）、Flashを422B（24B活性）とし、NVIDIAおよびNemotron Coalitionとの共同開発・事前学習を説明している。Mistral公式モデル文書はNanoの95B（6.7B活性）、1M文脈、画像入力を記載。公式発表はベンチマーク値や性能も説明しているが、これは配布元の評価・主張であり独立実測とは区別する。GGUFのサイズ、専用フォーク要件、記事著者のローカル環境での実行可能性は今回確認した公式資料では未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事: https://make-profit.net/2026/12/18/genai-lab-226-mistral-5-nano-flash-nemochonk-preview-dec-17-nano-95b-a7b-mxfp4-63gb-1m-context-image-input-flash-422b-a24b-258gb-aa-intelligence-index-35-7-40-4-nvidia-nemotron-coalition-mistral-5-eco/
Mistral公式発表: https://mistral.ai/news/mistral-5/
Mistral公式モデル文書: https://docs.mistral.ai/models/model-cards/mistral-5-nano

## 変更履歴

- 2026-12-24: 初回登録
