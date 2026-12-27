---
name: "Qwenputer"
genre: "coding-agent"
url: "https://github.com/divagr18/qwenputer"
repo: "divagr18/qwenputer"
license: "unknown"
stars: 959
language: "Python"
created: "2026-10-19"
updated: "2026-11-29"
forks: 134
open_issues: 4
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 49
size_kb: 5652
archived: false
flags: ["unverified"]
risk_notes: "リポジトリのライセンスはGitHub API上でunknown。README記載のベンチマーク、速度、動作結果は作者の報告で、独立した実測として確認していない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/crazyMLguy/status/2137088439292223934"]
fetched_at: "2026-12-27T23:26:33.732778+00:00"
---

# Qwenputer

## 出来ること

- READMEによると、Qwen3.5-4Bの重みに32-bit RISC-V CPUを組み込み、モデルのforward pass内でCとMicroPythonのコードを実行する。CPUのメモリにはQwen3.5のGated DeltaNet stateを利用し、READMEはriscv-tests suiteの通過を報告している。

## 目的・背景

- 言語モデルの重みにCPUをコンパイルして挿入し、外部のtool executorを使わずにモデル内部でコードを実行する実験。READMEでは、CPUがQwenのtool-call形式を受け取り、命令実行後のtool responseもモデル自身が生成すると説明している。

## 依存関係

- READMEのQuickstartでは、`uv sync --extra hf`を実行する。READMEはCPUの実行にTriton executorを使うと記載している。

## 実行条件

- READMEのQuickstartは、リポジトリの`experimental/riscv`ディレクトリで依存関係を同期し、Hugging Faceから`divagr1925/Qwen3.5-4B-Qwenputer`を取得して、firmwareを指定してチャットドライバーを実行する手順。READMEはL4上の速度も報告しているが、必要なGPUや最小メモリなどの条件は、このQuickstartの記載範囲では不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順:
```bash
git clone https://github.com/divagr18/qwenputer && cd qwenputer/experimental/riscv && uv sync --extra hf
hf download divagr1925/Qwen3.5-4B-Qwenputer --local-dir qwenputer-rv
uv run python -m chipformer.rv.chat qwenputer-rv --firmware tests/data/rv/calc-bridge.elf \
    --ask "Use calc: what is 123456789 * 987654321?"
```

## 変更履歴

- 2026-12-27: 初回登録
