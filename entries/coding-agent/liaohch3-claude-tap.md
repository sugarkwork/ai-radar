---
name: "claude-tap"
genre: "coding-agent"
url: "https://github.com/liaohch3/claude-tap"
repo: "liaohch3/claude-tap"
license: "MIT"
stars: 3397
language: "Python"
created: "2026-02-15"
updated: "2026-12-23"
forks: 302
open_issues: 48
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 9
size_kb: 129137
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、認証ヘッダーは記録前に置換される一方、リクエスト／レスポンス本文、URL、診断テキストはその対象外。記録内容の取り扱いに注意。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/GitTrend0x/status/2135994106551656509"]
fetched_at: "2026-12-24T08:47:03.681953+00:00"
---

# claude-tap

## 出来ること

- READMEでは、ローカルプロキシまたはローカルアプリのトランスクリプト監視を通じて、API通信とエージェントのコンテキストを閲覧できると説明されています。システムプロンプト、会話履歴、ツール定義・呼び出し、ストリーミング応答、トークン使用量、リクエスト差分を確認でき、実行ごとのトレースを自己完結型HTMLとして書き出せるとしています。

## 目的・背景

- READMEは、エージェントの挙動を証拠に基づいて調べ、隣接するリクエストを比較してプロンプトやメッセージ、ツール、パラメーターの変更箇所を特定する用途を挙げています。効果はREADMEの説明であり、独立した実測結果は提示されていません。

## 依存関係

- Python 3.11以降と、トレース対象にするクライアントが必要とREADMEにあります。導入例は `uv tool install claude-tap` または `pip install claude-tap` です。

## 実行条件

- READMEにはClaude Code、Codex CLI／App、Gemini CLI、Piなど複数の対応クライアントが列挙されています。Piの例は `claude-tap --tap-client pi -- --model openai-codex/gpt-5.3-codex-spark -p "hello"`。README上の対応表記であり、各環境での動作は独立確認していません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Python 3.11以降の環境で `uv tool install claude-tap` または `pip install claude-tap` を実行。2. 対象クライアントを `claude-tap` 経由で起動する。Piでは `claude-tap --tap-client pi -- --model openai-codex/gpt-5.3-codex-spark -p "hello"` の例がREADMEにあります。

## 変更履歴

- 2026-12-24: 初回登録
