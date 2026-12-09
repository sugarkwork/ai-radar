---
name: "qwen4-rs"
genre: "model-serving"
url: "https://github.com/tyrchen/qwen4-rs"
repo: "tyrchen/qwen4-rs"
license: "MIT"
stars: 19
language: "Rust"
created: "2026-12-07"
updated: "2026-12-09"
forks: 3
open_issues: 0
commits_30d: 37
commit_cadence: "daily"
commits_90d: 37
size_kb: 1438
archived: false
flags: ["unverified"]
risk_notes: "性能値はREADMEに記載された作者側の報告で、独立検証は未実施です。記載された測定環境はApple M5 Pro、統合メモリ64 GB、macOS 27.0.1です。"
type: "repo"
added: "2026-12-09"
first_seen: "2026-12-09"
sources: ["https://x.com/xiangxiang103/status/2130266004458774883"]
fetched_at: "2026-12-09T23:36:32.400836+00:00"
---

# qwen4-rs

## 出来ること

- 公式READMEによると、Apple Silicon上でQwen4-35B-A3Bをローカル推論し、HTTP/SSEサーバーとWeb UIを利用できます。OpenAIおよびAnthropic形式のAPIを提供すると説明されています。

## 目的・背景

- READMEは、MLXやPythonに依存しないRust製の推論エンジンとして説明しています。対象はApple Silicon向けです。

## 依存関係

- READMEは単体のqwen4バイナリを配布し、初回実行時にHugging Face Hubからモデル重みを取得すると説明しています。

## 実行条件

- READMEに記載された対象はApple Siliconです。性能値の測定環境として、Apple M5 Pro、統合メモリ64 GB、macOS 27.0.1が示されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の起動コマンドは `qwen4 serve --open` です。モデル重みがない場合は初回実行時に自動取得するとREADMEは説明しています。

## 変更履歴

- 2026-12-09: 初回登録
