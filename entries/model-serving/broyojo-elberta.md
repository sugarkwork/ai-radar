---
name: "Elberta"
genre: "model-serving"
url: "https://github.com/Broyojo/elberta"
flags: ["unverified"]
risk_notes: "READMEでは28 nm設計の配置配線完了、FPGA上のLinux起動とQwen3.5-9Bの参照実装とのトークン一致を作者が報告している。4 nmの32エージェント性能は設計上の数値であり、製造済み4 nmチップの実測値として扱わない。投稿の25 Wと単一エージェント139 tok/sは添付READMEでは確認できない。"
repo: "Broyojo/elberta"
stars: 37
forks: 3
open_issues: 0
size_kb: 42197
language: "Python"
created: "2026-10-14"
updated: "2026-12-08"
archived: false
license: "Apache-2.0"
commits_30d: 11
commits_90d: 100
commit_cadence: "weekly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/crazyMLguy/status/2136271999685267935"]
fetched_at: "2026-12-25T05:15:00.499016+00:00"
---

# Elberta

## 出来ること

- RISC-V RV64GC CPUと共有メモリ型NPUの設計を参照できる。RTL、ビット精度のC++機能モデル、PyTorchのnpuバックエンド、Qwen3.5 / Gemma 4向けC++推論エンジンを収録。推論エンジンはバッチ化したMTP投機的デコードとINT8/INT4 KVキャッシュを備えるとREADMEに記載されている。

## 目的・背景

- ローカルAIエージェントの生成トークン当たりの費用を抑えることを目的とする。Georgia Institute of Technologyの作者らは、4 nm設計でQwen3.5-9Bを32エージェント同時実行した場合に各44 tok/s、100万トークン当たり0.0055ドルと報告している。費用と性能は設計条件に依存する。

## 依存関係

- チップのビルドにはChipyard 1.14、Verilatorを使用。専用工程ではVCS、Design Compiler、CatapultとTSMC 28HPC+ライブラリが必要とされる。SynopsysツールとTSMCライブラリはリポジトリに含まれず、それぞれ別のライセンスが適用される。

## 実行条件

- READMEのビルド環境はLinuxサーバー。リポジトリはApache License 2.0と記載。Python、C++、Chiselの構成要素を含み、各検証工程には対応するツール環境が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Linuxの必要環境を用意し、RTLエンジンの単体テストは `cd npu/rtl/unit` の後、対象に応じて `make ENGINE=gemm test`、`make ENGINE=vxu test`、`make ENGINE=copy test` を実行する。機能モデルとISAの検証はリポジトリ直下で `make -C npu/func` を実行し、`sw/pynpu` に移動して `pytest tests` を実行する。README記載の手順に基づく。

## 変更履歴

- 2026-12-25: 初回登録
