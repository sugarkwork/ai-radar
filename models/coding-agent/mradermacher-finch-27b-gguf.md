---
name: "Finch-27B-GGUF"
genre: "coding-agent"
url: "https://huggingface.co/mradermacher/Finch-27B-GGUF"
model: "mradermacher/Finch-27B-GGUF"
license: "apache-2.0"
downloads: 776
likes: 1
created: "2026-12-29"
updated: "2026-12-29"
flags: ["unverified"]
risk_notes: "この27B版自体の評価結果は確認できない。配布者の説明では静的量子化版で、weighted/imatrix量子化は現時点で未提供。"
type: "model"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/rS_alonewolf/status/2137919066937397670"]
fetched_at: "2026-12-31T14:27:26Z"
---

# Finch-27B-GGUF

## 出来ること

- Finch-27BのGGUF量子化版をローカル推論環境で利用できる。配布ページにはQ2_KからQ8_0までの量子化形式と、llama.cpp、Ollama、Docker Model Runner、Lemonadeなどでの起動例がある。モデルの研究上の用途は、進化的探索のmutation operatorとして候補解を改良すること。

## 目的・背景

- Finchは、進化的探索の軌跡を教師信号としてLLMに探索・改良の振る舞いを学習させるEvolution Fine-Tuning（EFT）のモデル系列。公式研究資料は、371課題・約156K軌跡のデータセットと、保留した22課題での評価を説明している。これらの数値は研究で評価されたモデル群の報告であり、この27B量子化配布物の評価値ではない。

## 収録ファイル

- 配布ページ記載の量子化形式: mmproj-Q8_0、mmproj-f16、Q2_K、Q3_K_S、Q3_K_M、Q3_K_L、IQ4_XS、Q4_K_S、Q4_K_M、Q5_K_S、Q5_K_M、Q6_K、Q8_0。ページ上の概算サイズは約0.7〜28.7 GB。配布者は静的量子化と説明し、weighted/imatrix量子化は現時点で未提供としている。

## 実行条件

- GGUFに対応する推論ソフトが必要。Hugging Faceの配布ページにはllama.cppの`llama serve -hf mradermacher/Finch-27B-GGUF:Q4_K_M`および`llama cli -hf ...`の例がある。量子化ごとにファイルサイズが異なり、必要メモリや実機での速度・品質はこのページの記述だけでは確定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- llama.cppを用いる例: `llama serve -hf mradermacher/Finch-27B-GGUF:Q4_K_M`でローカルのOpenAI互換サーバーを起動するか、`llama cli -hf mradermacher/Finch-27B-GGUF:Q4_K_M`でCLIから実行する。配布ページには他の対応アプリ向け手順も掲載されている。

## 変更履歴

- 2026-12-31: 初回登録
