---
name: "MiniMax Sparse Attention (MSA / MSA2)"
genre: "model-serving"
url: "https://github.com/MiniMax-AI/MSA"
repo: "MiniMax-AI/MSA"
license: "MIT"
flags: ["unverified"]
risk_notes: "投稿の「KVキャッシュ1/4」「解码8倍」「全68層に配備」などの具体的な数値・配備範囲は、提示されたREADME本文では確認できません。README記載の機能・手順を根拠に登録し、投稿者の性能主張とは区別してください。"
stars: 472
forks: 79
open_issues: 17
size_kb: 23361
language: "Python"
created: "2026-06-11"
updated: "2026-12-07"
archived: false
commits_30d: 8
commits_90d: 8
commit_cadence: "weekly"
type: "repo"
added: "2026-12-08"
first_seen: "2026-12-08"
sources: ["https://x.com/NFT_Chen/status/2129994041165295950"]
fetched_at: "2026-12-08T13:34:54.581674+00:00"
---

# MiniMax Sparse Attention (MSA / MSA2)

## 出来ること

- READMEによると、MSA2はMiniMax-M4の長文脈学習・推論で使われるブロックスパース注意機構です。クエリヘッド間でトークンごとのkey/valueベクトルを共有し、マルチヘッドインデクサーでブロックを順位付けします。リポジトリには、SM100向けのdense FMHA、sparse top-k選択、ブロックスパース注意、paged FP8 decodeなどのカーネルが含まれます。

## 目的・背景

- READMEは、長文脈の学習・推論向けに、ブロック選択と注意計算を行うMSAおよびMSA2の実装を説明しています。投稿にある具体的な速度・メモリ削減値やM4全層への配備は、提示されたREADME本文からは確認できません。

## 依存関係

- README記載の導入手順は、CUTLASSサブモジュールを含めて取得し、Pythonパッケージをインストールするものです。CuTe-DSLスタックは`nvidia-cutlass-dsl`と`quack-kernels`を利用し、csrcカーネルは初回読み込み時にJITコンパイルされます。

## 実行条件

- README記載の要件はNVIDIA SM100 GPU、CUDA Toolkitと`nvcc`、Python 3.10以上、Linux x86_64です。aarch64は未テストで、WSLではJITビルドにMakefileの小変更が必要になる場合があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：`git clone --recursive https://github.com/MiniMax-AI/MSA.git msa`、`cd msa`、`pip install .`。確認例は`python tests/smoke/test_sparse_topk_forced.py`です。初回実行時はJITコンパイルに30秒から数分かかる場合があるとREADMEに記載されています。

## 変更履歴

- 2026-12-08: 初回登録
