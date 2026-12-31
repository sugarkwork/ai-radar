---
name: "Gemma 4 31B IT Heretic GGUF"
genre: "other"
url: "https://huggingface.co/mradermacher/gemma-4-31B-it-heretic-GGUF"
model: "mradermacher/gemma-4-31B-it-heretic-GGUF"
license: "apache-2.0"
downloads: 106674
likes: 14
created: "2026-04-04"
updated: "2026-04-15"
flags: ["unverified"]
risk_notes: "モデルカードの拒否率（15/100対99/100）とKL divergenceは配布者側の記載であり、独立実測として確認していない。投稿にある「拒否が少ない」「GGUF量子化向け」という表現は掲載時に投稿者の主張として区別する。"
type: "model"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/NFT_Chen/status/2125893681244782836"]
fetched_at: "2026-12-31T08:59:50.217056+00:00"
---

# Gemma 4 31B IT Heretic GGUF

## 出来ること

- Gemma 4 31B IT HereticをGGUF形式で配布するモデルリポジトリ。複数の量子化版があり、モデルカードにはllama.cppやOllamaなどでの利用例が掲載されている。

## 目的・背景

- 配布者の説明では、coder3101/gemma-4-31B-it-hereticを静的量子化したもの。元モデルカードはgoogle/gemma-4-31B-itにHeretic v1.2.0のARA（Arbitrary-Rank Ablation）を適用したdecensored版と説明している。

## 収録ファイル

- GGUF量子化ファイル。掲載一覧にはQ2_K、Q3_K_S、Q3_K_M、Q3_K_L、IQ4_XS、Q4_K_S、Q4_K_M、Q5_K_S、Q5_K_M、Q6_K、Q8_0があり、記載サイズは約12.0〜32.7 GB。

## 実行条件

- 必要メモリは量子化形式、推論ソフト、実行環境による。配布ページの例ではllama.cppを使いQ4_K_Mを指定してローカル実行する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布ページのllama.cpp例：`llama serve -hf mradermacher/gemma-4-31B-it-heretic-GGUF:Q4_K_M`でローカルサーバーを起動、または`llama cli -hf mradermacher/gemma-4-31B-it-heretic-GGUF:Q4_K_M`でCLIから実行する。Windows向けにはWinGetでのllama.cpp導入例も掲載されている。

## 変更履歴

- 2026-12-31: 初回登録
