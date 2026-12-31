---
name: "litellm-blood"
genre: "eval"
url: "https://github.com/BerriAI/litellm-blood"
repo: "BerriAI/litellm-blood"
license: "MIT"
stars: 12
language: "Rust"
created: "2026-12-26"
updated: "2026-12-27"
forks: 1
open_issues: 0
commits_30d: 17
commit_cadence: "weekly"
commits_90d: 17
size_kb: 268
archived: false
flags: ["unverified"]
risk_notes: "添付READMEはベンチマーク結果をbench/RESULTS.mdに案内しているが、その内容は提示されていないため、投稿にあるスループット・メモリ・遅延の数値は確認できない。READMEは両実装をproduction readyではないとしている。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/KOF97AI/status/2137883074805580023"]
fetched_at: "2026-12-31T19:47:20.310681+00:00"
---

# litellm-blood

## 出来ること

- LiteLLM-Labs/litellm-rustのゲートウェイコアの一部をBloodとRustで実装し、同じ設定とルートを使って比較する。README記載の対象にはAnthropic /v1/messages、OpenAI互換 /v1/responses、MCPプロキシ、ヘルス・モデル・ケイパビリティの各ルートなどが含まれる。

## 目的・背景

- ゲートウェイコアをBlood版とRust版で同じ挙動になるよう構築し、ベンチマークで比較する実験プロジェクト。READMEは、元のlitellm-rust全体の再実装ではなく、管理機能、Postgres状態、実プロバイダー呼び出しなどを含まないと説明している。

## 依存関係

- README記載のビルド要件はBlood 0.0.23、Rust、clang 18。

## 実行条件

- READMEの例では、両ゲートウェイとベンチマークが同じconfig.yaml形式を利用し、テスト・ベンチマークの上流先にはループバック上のHTTP mock-providerを使う。Blood版はREACTORS、Rust版はTOKIO_WORKER_THREADSでワーカー数を指定する。実プロバイダーへの呼び出し、TLS、Postgres状態は対象外と記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: (cd blood && blood pkg fetch)、BLOOD_CC=clang-18 build.sh、python3 bench/parity.py、(cd blood && blood check && blood test)、(cd rust && cargo test --release)。READMEによればparity.pyは両方へ同じリクエストを送り、差異があれば失敗する。

## 変更履歴

- 2026-12-31: 初回登録
