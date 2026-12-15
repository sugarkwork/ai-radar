---
name: "Inkling-2-Mini-GGUF (AtomicChat)"
genre: "model-serving"
url: "https://huggingface.co/AtomicChat/Inkling-2-Mini-GGUF"
model: "AtomicChat/Inkling-2-Mini-GGUF"
license: "apache-2.0"
downloads: 431864
likes: 118
created: "2026-11-20"
updated: "2026-12-08"
flags: ["unverified"]
risk_notes: "投稿者の「M5 Maxで122 tok/s対llama.cppで40 tok/s」「SSDからのMoE expert streamingでRAM 50%削減」という主張は、このモデルカードでは対象構成・測定条件・比較結果を確認できない。モデルカード記載のA100比較測定は別構成の測定で、投稿の性能主張を裏付けるものではない。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/atomic_chat_hq/status/2124953436055564594"]
fetched_at: "2026-12-15T08:42:28Z"
---

# Inkling-2-Mini-GGUF (AtomicChat)

## 出来ること

- AtomicChatが配布するInkling-2-MiniのGGUF量子化モデル群。モデルカードでは26.4Bパラメータ（3.4B active）のMoEモデルで、128 experts中8 expertsがactive、24層の中央12層を3回実行するlooped coreと説明されている。テキストと画像を入力でき、複数の量子化ファイルが掲載されている。画像入力には別途vision projectorが必要。

## 目的・背景

- 配布者は複数サイズのGGUFと、BF16を基準にした量子化比較データを公開している。掲載されたtop-1一致率とKLDは次トークン分布の比較であり、独立した実用品質評価や各環境での性能保証を示すものではない。

## 収録ファイル

- モデルカード掲載例：AD-IQ1_S 6.88 GB、AD-IQ1_M 7.26 GB、AD-IQ2_XXS 10.43 GB、AD-Q4_K 16.53 GB、Q4_K_M 17.38 GB、Q8_0 27.74 GB、BF16 52.2 GB。別途、画像入力用vision projectorファイルが掲載されている。

## 実行条件

- カードは基本的なGGUF実行要件としてllama.cpp b12600以降を案内している。また、任意のDSpark drafterを使用する手順は別途llama.cpp PR #32218のビルドを要し、カード記載のテスト済みcommitはe4b1cb5。GGUFと旧PR形式のファイルを混在させないようカードが注意している。必要メモリはモデルファイルサイズにKV cacheと約1 GBのbufferを加える見積もり。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの簡易例：llama.cppを導入し、`llama serve -hf AtomicChat/Inkling-2-Mini-GGUF:Q4_K_M` を実行する。カードにはほかにDocker、Ollama、Lemonadeでの実行例や、llama.cppをビルドしてモデルファイルを指定する手順も掲載されている。これらは掲載された手順であり、この候補の実機動作確認を示すものではない。

## 変更履歴

- 2026-12-15: 初回登録
