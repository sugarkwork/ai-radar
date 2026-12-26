---
name: "Inkling-2-Mini-Base-GGUF"
genre: "other"
url: "https://huggingface.co/AtomicChat/Inkling-2-Mini-Base-GGUF"
model: "AtomicChat/Inkling-2-Mini-Base-GGUF"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "量子化評価は配布者による同一データ上の評価で、各ファイル1回の測定。別データでは差が変わる可能性があると配布者が記載している。"
downloads: 27359
likes: 15
created: "2026-12-12"
updated: "2026-12-14"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/aiaicreate/status/2132477443084886466"]
fetched_at: "2026-12-26T15:51:14+00:00"
---

# Inkling-2-Mini-Base-GGUF

## 出来ること

- Inkling 2 Mini BaseのGGUF量子化モデルによるテキスト補完。モデルカードには任意のF16 vision projectorを併用する画像入力例も掲載されている。会話用に調整されたchat版ではなく、raw text completionと研究向けのBaseチェックポイント。

## 目的・背景

- 配布者によると、Thinking Machines Labが公開したNVFP4/MXFP8チェックポイントをBF16に変換後、llama.cppでテキスト重みを量子化した配布物。元チェックポイントで失われた精度は変換で復元できないと説明されている。

## 収録ファイル

- 複数のGGUF量子化ファイルを配布。モデルカード記載例ではQ4_K_Mが17.48 GB、AD-Q4_Kが16.61 GB。任意のF16 vision projectorは639 MB。モデルサイズは26B parameters、アーキテクチャはinkling2_loopと表示される。

## 実行条件

- モデルカードはInkling2Loop対応の新しいllama.cppビルドを案内し、macOS/Linux、Windows、Docker等の起動例を掲載。画像入力にはモデルファイルに加えてF16 projectorが必要。一般的な最低GPU・メモリ要件はページ上で確定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布ページのllama.cpp例: `llama-completion -m Inkling-2-Mini-Base-Q4_K_M.gguf -c 2048 -n 36 --temp 0 --no-conversation -p 'The capital of France is'`。画像入力例ではQ4_K_MとF16 projectorを指定して`llama-mtmd-cli`を使う。Baseにはchat templateがないため、配布者の例ではchat roleを加えないテンプレートを渡す。

## 変更履歴

- 2026-12-26: 初回登録
