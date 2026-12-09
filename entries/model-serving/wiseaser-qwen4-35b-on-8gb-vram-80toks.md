---
name: "Qwen4-35B-A3B on a single RTX 3060 8GB"
genre: "model-serving"
url: "https://github.com/wiseaser/qwen4-35b-on-8gb-vram-80toks"
repo: "wiseaser/qwen4-35b-on-8gb-vram-80toks"
license: "unknown"
stars: 307
language: "unknown"
created: "2026-12-05"
updated: "2026-12-08"
forks: 5
open_issues: 0
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 6
size_kb: 25
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿文はStrata 0.1.75.1での構成として述べるが、READMEのテスト環境およびパラメータ表は0.1.74を指定。READMEには0.1.75.1の比較結果もあるものの、投稿文の測定構成全体が0.1.75.1だったかは食い違いが残る。 投稿文はStrata 0.1.75.1での構成としている一方、READMEのテスト環境と主要パラメータ表は0.1.74。READMEには0.1.75.1の比較値もありますが、投稿文の構成全体が同版で測定されたかは確認できません。記載の速度・実用性は作者報告で、独立した再現確認はありません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-09"
first_seen: "2026-12-09"
sources: ["https://x.com/xiangxiang103/status/2130266004458774883"]
fetched_at: "2026-12-09T23:35:07.940507+00:00"
---

# Qwen4-35B-A3B on a single RTX 3060 8GB

## 出来ること

- README作者は、Windows上でRTX 3060 8 GB、RAM 32 GBの環境にQwen4-35B-A3BのUnsloth UD-IQ4_XS GGUFを配置し、Strataで推論する構成を記載しています。READMEの測定環境はStrata 0.1.74、CUDA 13版です。作者報告値は自然文のコーディングで72.9 tok/s、100Kコンテキストで80.5 tok/s、15Kプロンプトのprefillで1483 tok/s。反復性の高い出力での87.1 tok/sは通常性能ではなく最良ケースと説明されています。

## 目的・背景

- 大容量VRAMのGPUを使わず、モデルの256専門家をホストRAMに置き、使用頻度の高い専門家をGPUメモリにキャッシュする構成を共有するREADMEです。README作者は、ブラウザーや別モデルなどの負荷があると空き容量や速度が変わり得ると記載しています。

## 依存関係

- README記載の構成要素は、StrataのWindows CUDA 13版、Qwen4-35B-A3BのUnsloth GGUF、変換済みtrunk pack/GGUF、expert profile、MTP draft headです。配布物の入手先や依存関係の完全な一覧はREADME本文からは確認できません。

## 実行条件

- READMEの測定環境はWindows、RTX 3060 8 GB、Intel i5-12490F、使用可能RAM 31.8 GiB、NVMe SSD、Strata 0.1.74です。作者は専用推論サーバーとして測定し、測定中は他の負荷を動かしていないと説明しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのWindowsコマンド例に従い、`<STRATA_HOME>`と`<MODEL_DIR>`を実際の配置先に置き換えて実行します。`--pack`、`--native`、`--native-dense-gguf`、`--ple-gguf`、`--expert-profile`、`--mtp`にはREADMEの説明に対応するファイルパスを指定し、主要設定として`--expert-cache auto`、`--ple-io mmap`、`--gpu 0`、`--kv int8`、`--max-context 131072 --kv-grow`、`--spec 2`、`--vram-reserve-mib 384`、`--prefill auto`を渡します。READMEはWindowsでは`--ple-io mmap`が必要とし、直接I/Oは最初のプロンプトで失敗すると説明しています。

## 変更履歴

- 2026-12-09: 初回登録
