---
name: "Engram BF16テーブルの可逆圧縮スクリプトと圧縮ファイル"
genre: "other"
url: "https://huggingface.co/gwejgteheg/engram-compression-research"
model: "gwejgteheg/engram-compression-research"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "圧縮率・速度・ラウンドトリップ結果は配布ページ作者の報告で、独立した再測定や別環境での再現性は未確認。記載された復号手順は約41 GBの空きディスクを要求する。"
downloads: 0
likes: 0
created: "2026-12-07"
updated: "2026-12-09"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/rS_alonewolf/status/2131966089664016497"]
fetched_at: "2026-12-27T06:42:55.192412+00:00"
---

# Engram BF16テーブルの可逆圧縮スクリプトと圧縮ファイル

## 出来ること

- 配布ページには、Qwen4-35B-A3BのEngram BF16テーブル圧縮ファイルと、C製のrANS圧縮・復号コードが掲載されている。作者は元ファイル約40.96 GBを約26.81 GBに可逆圧縮したと報告している。

## 目的・背景

- 作者は、BF16重みの指数部に冗長性があるというDFloat11論文の着想を参照し、GPU推論向けではなく保存用の圧縮方式を試作したと説明している。用途例としてフル精度モデル重みのコールドストレージを挙げている。

## 収録ファイル

- `engram-BF16.gguf_file.er`（圧縮済みテーブル）、`src/engram_rans.c`（圧縮・復号・検証コード）、`src/engram_xf.c`（zstdフォールバック用の任意のプレーン変換）。

## 実行条件

- 復号にはOpenMP対応のCコンパイラ（gccまたはclang）と、約41 GBの空きディスクが必要と記載。`-march=native`は実行CPU向けにビルドし、移植性が必要なら外すよう案内されている。復号コードの実行環境やOSの網羅的な対応表は記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- ページ記載の手順は、`hf download gwejgteheg/engram-compression-research --local-dir .`で取得し、`gcc -O3 -march=native -fopenmp -o engram_rans src/engram_rans.c`でビルド、`./engram_rans dec -j $(nproc) engram-BF16.gguf_file.er Qwen4-35B-A3B-engram-BF16.gguf_file`で復号する。既存ファイルとの照合には`./engram_rans ver -j $(nproc) engram-BF16.gguf_file.er /path/to/Qwen4-35B-A3B-engram-BF16.gguf_file`を示している。

## 変更履歴

- 2026-12-27: 初回登録
