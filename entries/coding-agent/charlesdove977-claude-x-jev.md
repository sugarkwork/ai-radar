---
name: "Claude x Jev"
genre: "coding-agent"
url: "https://github.com/charlesdove977/claude-x-jev"
flags: ["unverified"]
risk_notes: "READMEの性能・精度・費用比較は作者が自身の受信箱216件で行ったとする報告で、独立検証は未確認。記載値を一般的な性能保証として扱わないこと。"
repo: "charlesdove977/claude-x-jev"
stars: 105
forks: 14
open_issues: 0
size_kb: 4944
language: "Python"
created: "2026-09-25"
updated: "2026-10-23"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 4
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/GitTrend0x/status/2122321417974727144"]
fetched_at: "2026-12-22T01:24:02.861811+00:00"
---

# Claude x Jev

## 出来ること

- Jevで項目を分類・判定・採点し、確信度に応じて処理を振り分けるClaude Code向けスキル。READMEでは、確信度の高い項目をラベルに応じて扱い、不確かな項目は全文をClaudeに渡す `/jev-route` など13種類のコマンドを説明している。Jevの出力は選択肢や数値であり、文章の作成・説明はClaudeが担うという役割分担も記載されている。

## 目的・背景

- 作者は、Jevに単一の判断をさせ、Claudeには文脈の読解や文章作成を任せる構成として説明している。README内の速度・費用・一致率の比較は作者による216件のメールでの報告であり、独立した実測ではない。

## 依存関係

- READMEによると、Python 3.8以降とOpenRouter APIキーが必要で、追加の依存関係はない。利用にはOpenRouterを通じたAPI呼び出しが含まれる。

## 実行条件

- README記載の導入コマンドは `npx claude-x-jev install --with-commands`。導入後にClaude Codeを再起動し、`/jev-setup` を実行して設定する。APIキーはシェルプロファイルで `OPENROUTER_API_KEY` として設定する手順が記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Python 3.8以降を用意し、OpenRouter APIキーをシェルプロファイルに `OPENROUTER_API_KEY` として設定する。2. `npx claude-x-jev install --with-commands` を実行する。3. Claude Codeを再起動し、`/jev-setup` を実行する。4. `/jev-classify` で分類するか、確信度で振り分ける場合は `/jev-route` を実行する。READMEでは `/jev-setup` がキー設定を案内し、1回のAPI呼び出しで接続を確認すると説明している。

## 変更履歴

- 2026-12-22: 初回登録
