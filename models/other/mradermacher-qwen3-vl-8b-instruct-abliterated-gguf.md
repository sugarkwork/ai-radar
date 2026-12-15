---
name: "Qwen3-VL-8B-Instruct-abliterated-GGUF"
genre: "other"
url: "https://huggingface.co/mradermacher/Qwen3-VL-8B-Instruct-abliterated-GGUF"
model: "mradermacher/Qwen3-VL-8B-Instruct-abliterated-GGUF"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "必要なハードウェア条件や実機での動作は確認されていない。投稿にある「無審查」の程度やモデルの応答特性も独立検証されていない。"
downloads: 130367
likes: 32
created: "2025-11-03"
updated: "2026-10-22"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/NFT_Chen/status/2121315359525617857"]
fetched_at: "2026-12-15T07:08:24.327873+00:00"
---

# Qwen3-VL-8B-Instruct-abliterated-GGUF

## 出来ること

- Qwen3-VL-8B-Instructを元にしたabliterated版の静的GGUF量子化モデルとして配布されています。配布ページにはllama.cppでローカルサーバーまたはCLIから実行する例があり、Q2_KからF16まで複数の量子化版が掲載されています。配布者はQ4_K_SとQ4_K_Mを「fast, recommended」と説明しています。

## 目的・背景

- 配布ページによると、本リポジトリはprithivMLmods/Qwen3-VL-8B-Instruct-abliterated-v1の静的量子化版です。投稿者は無審查版として紹介していますが、その性質や応答傾向の独立評価は確認できていません。

## 収録ファイル

- Q2_K、Q3_K_S/M/L、IQ4_XS、Q4_K_S/M、Q5_K_S/M、Q6_K、Q8_0、F16のGGUFファイルと、マルチモーダル補助ファイルmmproj-Q8_0およびmmproj-f16が掲載されています。ページ表示上のファイルサイズは量子化版により約3.28〜16.4 GB、mmprojは約752 MB〜1.16 GBです。

## 実行条件

- ページ掲載のllama.cpp手順はmacOS/Linux、Windows（WinGet）、ソースビルド、Dockerを案内しています。例ではQ4_K_Mを指定しています。必要なメモリや推奨GPUなどのハードウェア条件はページ上で確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布ページの例では、macOS/Linuxは `curl -LsSf https://llama.app/install.sh | sh`、Windowsは `winget install llama.cpp` で導入し、`llama serve -hf mradermacher/Qwen3-VL-8B-Instruct-abliterated-GGUF:Q4_K_M` でローカルのOpenAI互換サーバーを起動、または `llama cli -hf mradermacher/Qwen3-VL-8B-Instruct-abliterated-GGUF:Q4_K_M` でCLI推論します。これは配布ページ記載の手順で、実機での再現は未確認です。

## 変更履歴

- 2026-12-15: 初回登録
