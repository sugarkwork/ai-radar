---
name: "MemKernel"
genre: "agent-framework"
url: "https://github.com/flufy3d/MemKernel"
repo: "flufy3d/MemKernel"
stars: 167
forks: 19
open_issues: 0
size_kb: 916
language: "C++"
created: "2026-12-17"
updated: "2026-12-23"
archived: false
license: "MIT"
commits_30d: 33
commits_90d: 33
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/TheArthiAI/status/2135546715877036115"]
fetched_at: "2026-12-23T08:33:01.854128+00:00"
---

# MemKernel

## 出来ること

- 会話から関連する記憶を検索し、LLMへの入力を構成する。標準128 KB、設定範囲32 KB～4 MB。作者の100問の評価ではDeepSeek V4.1 Flashの正答数は履歴全文と同じ73問で、平均入力は108,106から1,567トークンになった。記憶書き込みには別途モデル呼び出しが必要。

## 目的・背景

- 長い会話の入力コスト、要約による識別子の欠落、古い決定の残存を抑える設計。作者の全500問でのスコアは67.8%。履歴全文との比較は100問のみ。コード課題19件では12件を解き、メモリなしと同数だった。

## 依存関係

- READMEによるとデータベースとPyTorchは不要。埋め込み・再ランキングモデルは別途動作し、作者記載のGPU使用量は合計1.71 GB。LinuxのHTTP処理にはlibcurl.so.4を利用する。

## 実行条件

- Windows/Linux、CPUまたはNVIDIA GPU。DeepSeek、OpenAI互換API、llama.cpp、vLLMとの連携を記載。C11 ABIを介してC/C++/Python/Rustホストに組み込み可能。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEが示す組み込み口は include/memkernel.h。ホスト側コールバックまたは借用した llama_model ポインタを利用し、ingest_turn() で会話を投入、prefetch() と recall() で記憶を取得する。具体的なビルドコマンドは取得済みREADME範囲に記載がない。

## 変更履歴

- 2026-12-23: 初回登録
