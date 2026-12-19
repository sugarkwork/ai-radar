---
name: "Tokenfold"
genre: "coding-agent"
url: "https://github.com/snchimata/tokenfold"
repo: "snchimata/tokenfold"
license: "Apache-2.0"
stars: 790
language: "Rust"
created: "2026-07-14"
updated: "2026-12-17"
forks: 35
open_issues: 9
commits_30d: 12
commit_cadence: "weekly"
commits_90d: 33
size_kb: 16659
archived: false
flags: ["unverified"]
risk_notes: "投稿の「無損失で63.9%削減」「剪枝で最大96.3%削減」とDeepSeek Harness対応は、添付READMEでは確認できない。READMEの比較ベンチマークは別条件（Headroomとの比較）で、114件の復元結果も投稿の数値を裏付けるものではない。"
type: "repo"
added: "2026-12-19"
first_seen: "2026-12-19"
sources: ["https://x.com/NFT_Chen/status/2121962262974054469"]
fetched_at: "2026-12-19T06:21:59.601668+00:00"
---

# Tokenfold

## 出来ること

- 公式READMEによると、TokenfoldはログやJSONなどの反復するツール出力をローカルで圧縮するRustエンジン。Claude Code/Codex向けのCLIとプロキシ、Python・Node.js・Rust向けSDK、OpenAI互換クライアント用プロキシ、MCP経由の圧縮ツールが案内されている。標準のエージェント起動ではSelect機能は動作せず、Select v3は任意の機能として説明されている。

## 目的・背景

- READMEは、エージェントのログや構造化データがコンテキストを消費する問題に対し、反復するフィールドをまとめてトークン使用量を減らす用途を示している。README掲載の比較ベンチマークはHeadroomとのオフライン比較であり、投稿記載の63.9%・96.3%という数値やDeepSeek Harnessでの結果を確認する資料ではない。

## 依存関係

- Python SDKはCPython 3.11以上、TypeScript/Node.js SDKはNode.js 22以上。Select v3のINT8モデルを使う場合はPython依存関係が追加で必要とREADMEに記載されている。

## 実行条件

- READMEのCLIオフラインデモはLinux、macOS、Windows x64上のNode.js 22以上で実行する手順。Claude CodeまたはCodexとのエージェント連携にはCLIとプロキシの両方が必要とされ、ビルドする場合はリポジトリ指定のRustツールチェーンを使う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Python SDKは仮想環境で `python -m pip install tokenfold` を実行し、`from tokenfold import prepare, restore` で読み込む。READMEの例では `prepare(records, target_tokens=32, require_target=True)` の出力を `restore(decision.output)` で復元し、JSONを元データと比較する。Claude Code/Codex連携ではCLIとプロキシを用意してPATHに置き、`tokenfold launch claude` または `tokenfold launch codex` を実行する。

## 変更履歴

- 2026-12-19: 初回登録
