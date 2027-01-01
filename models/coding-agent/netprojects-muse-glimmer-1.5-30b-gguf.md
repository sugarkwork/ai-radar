---
name: "Muse-Glimmer-1.5-30B-GGUF"
genre: "coding-agent"
url: "https://huggingface.co/netprojects/Muse-Glimmer-1.5-30B-GGUF"
model: "netprojects/Muse-Glimmer-1.5-30B-GGUF"
license: "apache-2.0"
downloads: 66296
likes: 3
created: "2026-12-19"
updated: "2027-01-01"
flags: ["unverified"]
risk_notes: "配布元はQ6_K_XLを23.5 GB、48 GB Mac向けと案内し、画像用Q8 mmprojを別途2.1 GBとしている。48 GB環境での動作や投稿にある別4bit版の速度値は、この登録対象のQ6_K_XLの独立実測を示すものではない。速度値は配布者の記載として扱う。"
type: "model"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/ren_ai_coach/status/2137671598106615890"]
fetched_at: "2027-01-01T17:50:40Z"
---

# Muse-Glimmer-1.5-30B-GGUF

## 出来ること

- MetaのMuse-Glimmer-1.5-30Bをllama.cpp向けGGUFとして利用できる。配布元はコーディングとエージェント作業向けのモデルと説明し、画像入力とツール呼び出しに対応すると記載している。複数の量子化ファイルがあり、画像入力には別のmmprojファイルを追加する。

## 目的・背景

- NetProjectsによるGGUF変換・量子化配布。配布元は、元モデルのBF16版との次トークン一致率やKL、固定問題での回答数を掲載している。これらは配布ページ記載の評価であり、評価範囲は短い文書窓・モデル回答窓や50問の数学問題などに限られ、一般的な品質を保証するものではない。

## 収録ファイル

- 配布元の一覧ではQ6_K_XLが23.5 GB、Q6_Kが22.9 GB。Q6_K_XLは48 GB Mac向けと案内されている。画像入力用のmmprojはBF16 3.9 GB、Q8_0 2.1 GB、Q4_K_M 1.3 GB。ページには他の量子化版やDFlash drafterファイルも掲載されている。

## 実行条件

- 配布元はllama.cppを2026年12月18日以降のものとし、commit f35cbcacでテストしたと記載。サンプル起動設定はコンテキスト32768、画像入力用mmproj指定、-ngl 99を含む。必要メモリは量子化版、コンテキスト長、画像用ファイル等で変わる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- llama.cppの例: `llama-server -m Muse-Glimmer-1.5-30B-Q6_K_XL.gguf --mmproj mmproj-Muse-Glimmer-1.5-30B-Q8_0.gguf --jinja -ngl 99 -c 32768`。実際のファイル名と配置は配布ページのファイル一覧に合わせる。配布ページにはllama.cppのほか、Ollama、vLLM、Docker等の起動例もある。

## 変更履歴

- 2027-01-01: 初回登録
