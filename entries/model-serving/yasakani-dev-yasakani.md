---
name: "YASAKANI"
genre: "model-serving"
url: "https://github.com/yasakani-dev/yasakani"
repo: "yasakani-dev/yasakani"
license: "Apache-2.0"
stars: 208
language: "Python"
created: "2026-11-12"
updated: "2026-12-12"
forks: 39
open_issues: 13
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 22523
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿はWindows・RTX 5090・Qwen3.8-27Bのみ対応と述べるが、READMEはWindowsまたはLinux、Qwen3.8-27BとQwen4-35B-A3Bを記載し、Inkling-2 MiniとGemma 4 31Bも実験的対応としている。 投稿はWindows・RTX 5090・Qwen3.8-27Bのみ対応と説明しているが、提供された公式READMEはWindowsまたはLinux、Qwen3.8-27BとQwen4-35B-A3B（ほか実験的モデル）を記載している。投稿にある529対290 tokens/s、12.37GB、v0.1.1のツール呼び出しについては、提供されたREADME部分では確認できない。README記載の性能・機能は作者の説明であり、独立した実機検証はしていない。"
type: "repo"
added: "2026-12-13"
first_seen: "2026-12-13"
sources: ["https://x.com/neuronxwhite/status/2121451762859323696"]
fetched_at: "2026-12-13T12:24:50.825579+00:00"
---

# YASAKANI

## 出来ること

- ローカル環境でQwen3.8-27BとQwen4-35B-A3Bを推論するエンジン。ブラウザー上でチャット、会話の分岐、診断、ファイル添付、コード編集を行えるとREADMEは説明している。OpenAI互換API経由でCursor、Cline、Roo Code、Claude Code、Continueなどのツールにも接続できる。

## 目的・背景

- 単一のNVIDIA RTX GPUで動かす高速なローカル推論エンジンとしてREADMEに紹介されている。READMEによると、開発者がテストしたGPUはRTX 5090のみ。

## 依存関係

- README抜粋では、NVIDIA RTX GPUが実行環境として記載されている。その他の依存関係は提供された範囲では確認できない。

## 実行条件

- READMEはWindowsまたはLinuxのPCと、単一のNVIDIA RTX GPUを記載している。対応モデルとしてQwen3.8-27B、Qwen4-35B-A3Bを挙げ、Inkling-2 MiniとGemma 4 31Bは実験的対応としている。開発者によるGPU上のテストはRTX 5090のみ。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 提供されたREADME抜粋には「zero-terminal browser setup」とあるが、具体的な導入手順やコマンドは確認できない。

## 変更履歴

- 2026-12-13: 初回登録
