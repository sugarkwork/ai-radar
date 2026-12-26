---
name: "Muse-Glimmer-1.5-30B-Uncensored-HauhauCS-Aggressive"
genre: "model-serving"
url: "https://huggingface.co/HauhauCS/Muse-Glimmer-1.5-30B-Uncensored-HauhauCS-Aggressive"
model: "HauhauCS/Muse-Glimmer-1.5-30B-Uncensored-HauhauCS-Aggressive"
license: "other"
downloads: 35639
likes: 56
created: "2026-12-22"
updated: "2026-12-22"
flags: ["unverified"]
risk_notes: "「最大約3倍の速度向上」「拒否なし」等はモデルカード上の配布者の主張で、独立した実測・検証は確認していない。商用利用等についてモデルカードは帰属表示とSHA-256開示の追加条件を記載しているため、利用前にLICENSEとNOTICEの適用条件を確認すること。"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ai_hakase_/status/2136631086096536007"]
fetched_at: "2026-12-26T09:05:42Z"
---

# Muse-Glimmer-1.5-30B-Uncensored-HauhauCS-Aggressive

## 出来ること

- モデルカードでは、テキスト・画像・動画の理解、ツール呼び出し、GGUF量子化版でのローカル推論に対応すると説明。画像・動画入力にはテキスト量子化ファイルに加えてF16のmmprojが必要。DFlash-2ドラフターを使った推論高速化の設定例も掲載されている。これらの機能説明および最大約3倍という速度は配布者の記載で、独立検証結果ではない。

## 目的・背景

- 配布者はMetaのMuse-Glimmer-1.5-30Bを基にした非検閲版と説明し、拒否応答を除いた変更であると主張している。元モデルの能力を変えていない、拒否ベンチマークで拒否が見つからなかったという記述も配布者による報告。

## 収録ファイル

- Q8_K_P、Q6_K_P、Q5_K_P、Q4_K_P、Q3_K_P、Q2_K_P等のGGUF量子化版、画像・動画入力用F16 mmproj、DFlash-2用Q8_0およびQ4_Kドラフターを案内。BF16 Safetensors版は別の配布ページへのリンクとして案内されている。

## 実行条件

- モデルカードはllama.cpp、vLLM、Ollama等の実行例を掲載。量子化版の例ではllama.cppからIQ2_Mを指定して起動できる。個々の量子化版のファイルサイズは一覧に記載。必要な実機メモリや環境ごとの性能はここでは確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカード記載の例：llama.cppを用意し、`llama serve -hf HauhauCS/Muse-Glimmer-1.5-30B-Uncensored-HauhauCS-Aggressive:IQ2_M` でサーバー起動、または同じモデル指定で `llama cli -hf ...:IQ2_M` を実行する。画像・動画入力では対応するF16 mmprojを併せて読み込む。

## 変更履歴

- 2026-12-26: 初回登録
