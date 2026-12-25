---
name: "検索エンジンを作らせるベンチマークSearch-Engine-Benchを、ローカルLLMで解かせてみた"
genre: "eval"
url: "https://zenn.dev/matsushima_a/articles/day-076-search-engine-bench-cli"
published: "2026-12-15"
author: "matsu"
flags: []
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/twryunosuke/status/2133537641648062665"]
fetched_at: "2026-12-25T06:19:39.601614+00:00"
---

# 検索エンジンを作らせるベンチマークSearch-Engine-Benchを、ローカルLLMで解かせてみた

## テーマ

- Search-Engine-Benchのrust-bm25-searchを、OllamaのローカルLLMとCodexを組み合わせてWSL2で実行した事例。ツール呼び出し、ファイル編集、ビルド、採点結果を追跡している。

## 著者の主張

- 筆者によると、CPUのみの24タスクをdry-runで調べ、2件はエージェント用認証情報だけで採点まで実行できた。RTX 5060 Ti 16GB環境でgemma4 e4bを使った2時間枠の試行では、2分46秒で終了し、ファイルは雛形のまま、rewardは0.0だった。apply_patchの引数エラーを8回繰り返し、最後にcargoが見つからなかったと報告している。

## 裏取り・注意点

- 記事にはWindows 11のWSL2、Docker Engine 29.10.0、CLI 0.1.0と対象コミットが記載されている。筆者はゲートウェイのnftablesルール変更、Harbor 0.23.0への固定、Ollamaのnum_ctx拡張を回避策として報告。通信隔離の仕組みを変更したため、筆者自身が公式条件とは異なる実行と明記している。結果はこの環境と試行の報告であり、モデル一般の性能を示す独立実測ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- matsuによるZenn記事。記事内ではSearch-Engine-Benchのコード、論文「Can Coding Agents Build Search Engines?」、検証リビジョンadb1197c0a711446cff81262d02f05f92a2d08e1を挙げ、ログと修正差分の配置先をexperiments/day-076/としている。

## 変更履歴

- 2026-12-25: 初回登録
