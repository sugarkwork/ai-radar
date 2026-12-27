---
name: "Clairvoyance-2b-GGUF"
genre: "model-serving"
url: "https://huggingface.co/mradermacher/Clairvoyance-2b-GGUF"
model: "mradermacher/Clairvoyance-2b-GGUF"
license: "other"
downloads: 3351
likes: 1
created: "2026-12-09"
updated: "2026-12-18"
flags: []
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/rS_alonewolf/status/2131318030990991568"]
fetched_at: "2026-12-27T19:23:07Z"
---

# Clairvoyance-2b-GGUF

## 出来ること

- 視覚・言語系モデルのGGUF量子化ファイルを配布。配布ページにはQ2_KからF16までの量子化種別と、マルチモーダル補助ファイルmmproj-Q8_0、mmproj-f16が掲載されている。

## 目的・背景

- 配布者は本配布物をsumergoconicio/Clairvoyance-2bの静的量子化版と説明。モデルツリーにはLiquidAI/LFM3-1.7B-Base、LiquidAI/LFM3-VL-2B、sumergoconicio/Clairvoyance-2bが上流として表示されている。

## 収録ファイル

- Q2_K、Q3_K_S/M/L、IQ4_XS、Q4_K_S/M、Q5_K_S/M、Q6_K、Q8_0、F16のGGUFと、mmproj-Q8_0、mmproj-f16を掲載。配布ページの一覧では量子化種別により約0.3～3.6 GB。

## 実行条件

- 配布ページにllama.cppのmacOS/Linux、Windows、ソースビルド、Docker向け利用例がある。例ではQ4_K_Mを指定してllama serveまたはllama cliを起動する。具体的な必要メモリ等のハードウェア条件はページに記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布ページのllama.cpp例では、macOS/Linuxはllama.appインストーラー、Windowsはwinget install llama.cppを案内し、Q4_K_Mを指定してserveまたはcliを起動する。Docker例はdocker model run hf.co/mradermacher/Clairvoyance-2b-GGUF:Q4_K_M。

## 変更履歴

- 2026-12-27: 初回登録
