---
name: "DFlash2-Agnes-3.1-Flash-SWIM-VRAMfree-XS-GGUF"
genre: "model-serving"
url: "https://github.com/vmfu/DFlash2-Agnes-3.1-Flash-SWIM-VRAMfree-XS-GGUF"
repo: "vmfu/DFlash2-Agnes-3.1-Flash-SWIM-VRAMfree-XS-GGUF"
license: "Apache-2.0"
stars: 0
language: "Python"
created: "2027-01-01"
updated: "2027-01-01"
forks: 0
open_issues: 0
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 6
size_kb: 516
archived: false
flags: ["unverified"]
risk_notes: "速度・VRAMの数値はREADMEに記載された開発者測定で、独立した再測定は未確認。記載の測定はRTX 4070 Ti SUPERとIsValorum MicroPlus V3 Abliterated trunk等の特定条件に基づき、別GPU、thinking有効の長時間セッション、非abliterated trunkでは未測定。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/rS_alonewolf/status/2139278019222970812"]
fetched_at: "2027-01-02T10:12:46.929587+00:00"
---

# DFlash2-Agnes-3.1-Flash-SWIM-VRAMfree-XS-GGUF

## 出来ること

- Agnes-AI/Agnes-3.1-Flash向けのDFlash2ドラフトGGUFを使い、llama.cppで投機的デコードを構成する。READMEはタップ層を `[20, 24, 28, 32, 36]` から `[20, 32, 36, 40, 44]` に対応付ける方法と、`remap_taps.py` による変更手順を掲載している。

## 目的・背景

- READMEの説明では、Agnes 3.1 FlashはQwen4-35B-A3Bの層16〜19を3回繰り返した構成であり、Qwen4由来ドラフトのタップ位置を元の層に対応させることで、ドラフトが参照する状態を合わせる。再学習は不要と説明されている。

## 依存関係

- READMEのQuick startには `llama.cpp` の `qwen4exp` と `--ple` が必要と記載され、使用ビルドは b12973以降かつ `attn_mix` tap対応。Agnes-3.1-Flash GGUFのshard 1、Qwen4-35B-A3B GGUFのshard 2（n-gram table）、このリポジトリのドラフトGGUFを指定する例がある。

## 実行条件

- README記載の起動例は `llama-server` に `--spec-type draft-dflash2`、`--spec-draft-feature-source attn_mix` などを指定する。開発者の測定条件にはRTX 4070 Ti SUPER、MicroPlus trunk、greedy、最大ドラフト長5などが含まれる。別GPU、thinking有効の長時間セッション、非abliterated trunkは未測定とREADMEに記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick startにある構成で、Agnes-3.1-Flash GGUFを `-m`、Qwen4-35B-A3Bのn-gram tableを `--ple`、本リポジトリのドラフトGGUFを `--model-draft` に指定し、`--spec-type draft-dflash2` と `--spec-draft-feature-source attn_mix` を付けて `llama-server` を起動する。別のQwen4-35B-A3B drafterを使う場合は、README記載の `python remap_taps.py <draft>.gguf` でタップ層を変更する。

## 変更履歴

- 2027-01-02: 初回登録
