---
name: "FLACT"
genre: "model-serving"
url: "https://github.com/fashffffffff/flact"
repo: "fashffffffff/flact"
license: "MIT"
stars: 28
language: "Rust"
created: "2026-12-15"
updated: "2026-12-16"
forks: 2
open_issues: 4
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 6
size_kb: 1313
archived: false
flags: ["unverified"]
risk_notes: "README記載の性能値と動作条件は作者の報告。独立した再現性確認は未実施。"
type: "repo"
added: "2026-12-17"
first_seen: "2026-12-17"
sources: ["https://x.com/rS_alonewolf/status/2133127301542138240"]
fetched_at: "2026-12-17T03:09:47.331676+00:00"
---

# FLACT

## 出来ること

- READMEでは、疎なMixture-of-Experts（MoE）言語モデル向けの推論エンジン兼重みコンパイラと説明されている。Qwen4向けエディションは30B〜40B級でVRAMとRAMに収まるモデル、3tierエディションはRAMを超える100B〜320B以上のモデルを対象とし、後者はNVMeストリーミングに対応すると記載。OpenAI HTTP/SSEサーバー、GGUF・Safetensorsローダー、KVキャッシュ、CUDA Graphs、MTP speculative decodingなどもREADMEが挙げている。

## 目的・背景

- READMEの説明では、VRAMに収まらないMoEの重みをCPUオフロードすると、重み転送がデコード速度を制限する。FLACTは頻繁に使う専門家をGPUに置き、その他をCPUで並列処理する設計とされる。Qwen4-35B-A3Bについて8GB GPU・32GB RAM・128Kコンテキストで106〜117.5 tok/sなどの性能値を掲載している。これらはREADMEおよび投稿者による測定報告で、独立検証結果ではない。

## 依存関係

- README記載ではRust 2021の標準ライブラリのみを使用し、CUDA C++カーネルはSM 8.0以上、x86_64ではAVX-VNNIカーネルとスカラー実装へのフォールバックを備える。CUDA対応エディションのビルドにはCUDA Toolkitが必要とされる。

## 実行条件

- README記載の主な実行環境はLinux。CUDA実行にはSM 8.0以上のGPUが必要。Qwen4向けの例は8GB VRAMと32GB RAM、3tierのGLM-5.3-Flash例は8GB VRAM・32GB RAM・NVMeを使用したと作者が報告している。配布バイナリはREADMEによればLinux環境の条件（sm_89、CUDA 13、glibc 2.44以上）に合う場合に利用できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のLinux向けインストール例：`curl -fsSL https://raw.githubusercontent.com/fashffffffff/flact/main/scripts/install.sh | bash -s -- --edition qwen4`。実行前の内容確認には末尾に`--dry-run`を付ける。3tierは`--edition 3tier`、熱監視ツールのみは`--edition guard`を指定する。ローカルソースからは`make qwen4`、`make 3tier`、`make guard`または`make full`でビルドする。

## 変更履歴

- 2026-12-17: 初回登録
