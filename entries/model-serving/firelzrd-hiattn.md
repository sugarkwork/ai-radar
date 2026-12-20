---
name: "hiattn (HIA for llama.cpp)"
genre: "model-serving"
url: "https://github.com/firelzrd/hiattn"
repo: "firelzrd/hiattn"
license: "MIT"
stars: 0
language: "C++"
created: "2026-12-18"
updated: "2026-12-20"
forks: 0
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 428405
archived: false
flags: ["unverified"]
risk_notes: "README記載の速度・長文コンテキスト対応は配布者の報告で、独立した実機検証は未確認です。記載された設定での実用性や再現性も未確認です。"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/rS_alonewolf/status/2134662607135215981"]
fetched_at: "2026-12-20T19:39:14.932660+00:00"
---

# hiattn (HIA for llama.cpp)

## 出来ること

- READMEによると、llama.cppのCUDAバックエンドにHIA（Hierarchical Indexed Attention）を加え、長いコンテキストの生成を高速化する構成です。古いKVキャッシュを索引化し、関連するセルを読み、それ以外は要約で代用すると説明されています。VRAMが不足する場合は古いセルをRAMへ移せるとしています。

## 目的・背景

- Full Attentionは各トークン生成時にKVキャッシュ全体を読むのに対し、HIAは索引を使って読むセルを絞り、残りを要約で扱うという説明です。READMEのRTX 3090比較表では、Inkling-2-Miniの約1,038kコンテキストでHIA 50.5 tok/s、Qwen2.5-7B-Instruct-1Mの993kで47.0 tok/sと報告されています。これらはREADME記載の測定結果です。

## 依存関係

- READMEにはCUDAバックエンドを有効にしたビルド手順があります。個別の依存ライブラリ一覧はREADMEに記載されていません。

## 実行条件

- READMEに記載のビルド条件はCUDA有効（`GGML_CUDA=ON`）です。HIAは既定では無効で、環境変数で有効化します。例では単一のサーバースロット（`-np 1`）が必要とされ、複数スロットではHIAは使われないと説明されています。`HIATTN_PLANES=1`を指定するとVRAMが不足した際に古いセルをRAMへ移す設定となり、指定しない場合はキャッシュ全体をVRAMに収める必要があるとされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のビルド例：
```sh
cmake -B build -DGGML_CUDA=ON -DCMAKE_BUILD_TYPE=Release
cmake --build build -j --target llama-server llama-hiattn-eval
```
Qwen2.5-7B-Instruct-1Mの起動例：
```sh
HIATTN=1 HIATTN_PP=1 HIATTN_REST=2 HIATTN_PLANES=1 \
HIATTN_READ_GROUPS=6144,1216,512,512 HIATTN_ALIKE=6 HIATTN_SUBS=32 \
  build/bin/llama-server -m Qwen2.5-7B-Instruct-1M-IQ4_NL.gguf -c 262144 -fa on -ctk q8_0 -ctv q8_0 -np 1
```
モデルファイルの入手手順や、他モデル向けの詳細設定はREADMEが案内するドキュメントを参照してください。

## 変更履歴

- 2026-12-20: 初回登録
