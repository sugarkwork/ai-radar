---
name: "AI Paper Checking"
genre: "prompt-design"
url: "https://github.com/zlab-princeton-internal/ai-paper-checking"
flags: ["unverified"]
risk_notes: "投稿にある複数Agentによる並列チェック、チェック対象の詳細、中英双語の審査報告書についてはREADMEに記載がなく、未確認。Claude Code以外のエージェントでの品質比較結果も記載されていない。"
repo: "zlab-princeton-internal/ai-paper-checking"
stars: 334
forks: 37
open_issues: 0
size_kb: 38
language: "unknown"
created: "2026-04-05"
updated: "2026-05-11"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/NFT_Chen/status/2133629467398750530"]
fetched_at: "2026-12-25T03:28:31.837001+00:00"
---

# AI Paper Checking

## 出来ること

- 学術的な機械学習論文をチェックするためのプロンプト集。Claude Codeから英語版と中国語版のプロンプトを読み込ませて利用する。

## 目的・背景

- Zhuang Liuが自身の研究グループ向けに作成した論文チェック用ガイド。他の利用者も採用・改変できるとREADMEに記載されている。

## 依存関係

- 作者はClaude CodeとOpusモデルの利用を推奨している。CodexやGemini CLIも比較用に試せると説明している。

## 実行条件

- 論文のプロジェクトフォルダでClaude Codeを開き、作者推奨のOpusモデルとmax effort設定で実行する。OSや必要バージョンの指定はREADMEにない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `git clone https://github.com/zlab-princeton-internal/ai-paper-checking.git` を実行する。
2. 論文のプロジェクトフォルダでClaude Codeを開く。
3. `Read both ai-paper-checking/PROMPT.md and ai-paper-checking/PROMPT_CN.md, then check this paper.` と入力する。

## 変更履歴

- 2026-12-25: 初回登録
