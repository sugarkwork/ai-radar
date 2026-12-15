---
name: "AtomicChat Arete-27B GGUF"
genre: "model-serving"
url: "https://huggingface.co/AtomicChat/Arete-27B-GGUF"
model: "AtomicChat/Arete-27B-GGUF"
license: "apache-2.0"
downloads: 3556
likes: 19
created: "2026-11-08"
updated: "2026-11-08"
flags: ["unverified"]
risk_notes: "unverified。量子化の一致率・ファイルサイズなどの数値は配布者AtomicChatによる測定報告で、独立実測ではない。実用時の性能や手元の環境での再現性は未確認。必要メモリはコンテキスト長などでも変わる。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/crazyMLguy/status/2120030649595859235"]
fetched_at: "2026-12-15T07:50:01Z"
---

# AtomicChat Arete-27B GGUF

## 出来ること

- Nous ResearchのArete-27BをGGUF形式で利用できる。配布者の説明では、Q4_K_Mは16.8 GBでBF16基準とのtop-1 agreementが95.89%、Q8_0は28.6 GBで98.87%。画像入力には量子化ファイルとは別にvision projectorが必要。これらの数値は配布者による測定報告で、独立検証値ではない。

## 目的・背景

- AtomicChatは独自のimportance matrixを使った量子化版として公開している。元モデルはNous ResearchがQwen3.8-27Bを教師ありファインチューニングしたArete-27B。AtomicChatの説明では、画像エンコーダーとアーキテクチャはQwen3.8-27B由来で、Areteにはmulti-token prediction headがない。

## 収録ファイル

- GGUF量子化ファイルとしてAD-IQ3_S、AD-IQ4_XS、AD-Q4_K_M、AD-Q5_K_M、AD-Q6_K、Q8_0を掲載。配布者の記載サイズは順に13.6、16.2、16.8、19.9、24.6、28.6 GB。画像入力用の別ファイルはmmproj-Arete-27B-F16.ggufまたはmmproj-Arete-27B-BF16.gguf。

## 実行条件

- モデルカードはqwen35アーキテクチャ対応の新しいllama.cppを必要条件とし、b12205 (a691b2345)でビルド・テストしたと記載。カード上のサイズは量子化ファイルの容量であり、実行時はコンテキストに応じたKV cache等のメモリも必要。画像入力では配布者がimage-min-tokens 1024以上を指定するよう説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- llama.cppの例: `llama-server -m Arete-27B-AD-Q4_K_M.gguf -ngl 99 -c 8192`。thinkingを無効にする例: `--chat-template-kwargs '{"enable_thinking": false}'`。画像入力はllama-mtmd-cliで量子化ファイルと `--mmproj mmproj-Arete-27B-F16.gguf` を指定し、`--image your-photo.jpg --image-min-tokens 1024` を付ける。これらはモデルカード記載の手順で、こちらでは実行していない。

## 変更履歴

- 2026-12-15: 初回登録
