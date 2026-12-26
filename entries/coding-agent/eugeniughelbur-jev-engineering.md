---
name: "jev-engineering"
genre: "coding-agent"
url: "https://github.com/eugeniughelbur/jev-engineering"
repo: "eugeniughelbur/jev-engineering"
license: "MIT"
stars: 20
language: "Python"
created: "2026-09-20"
updated: "2026-10-25"
forks: 6
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 7
size_kb: 2853
archived: false
flags: ["unverified"]
risk_notes: "READMEにある比較結果・性能値は作者が記載した測定結果で、ここでは独立に再検証していない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/GitTrend0x/status/2136816912818409615"]
fetched_at: "2026-12-26T21:57:01.213940+00:00"
---

# jev-engineering

## 出来ること

- Claude Codeなどのコーディングエージェントがコマンドを実行する前に、正規表現による拒否ルール、読み取り専用の許可リスト、Jev判定、しきい値の順で判定するゲートを提供する。READMEではobserve、auto、guard、enforceの4モードを説明している。ほかに、GitHub Actionによるコードレビュー経路選択、モデル階層の選択、候補の順位付け、コンテキスト項目の保持判定を紹介している。

## 目的・背景

- READMEでは、セッション内の会話内容ではなくコマンド自体を判定する追加チェックとしてjev-gateを説明している。エラー、タイムアウト、APIキー不在時はエージェント側の通常の許可確認に戻る設計と記載されている。

## 依存関係

- jev-gateの例ではTypeSafe JevをOpenRouter経由で利用し、OPENROUTER_API_KEYを設定する。README記載の導入例はClaude Codeのプラグインマーケットプレイスを使う。

## 実行条件

- READMEのクイックスタートではClaude Codeの再起動後、observeモードで10分ほど記録し、/jev-statusで判定を確認してから/jev-onで有効化する手順を示している。単体実行例ではリポジトリをcloneし、OPENROUTER_API_KEYを環境変数に設定してjev_gate.pyを実行する。Codex、Cursor、OpenCode向けの連携案内もあるが、READMEはCodexについてのみ「tested live」と記載している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `claude plugin marketplace add eugeniughelbur/jev-engineering`、続けて `claude plugin install jev-engineering@jev-engineering` を実行する。2. `~/.claude/settings.json`にOPENROUTER_API_KEYを設定してClaude Codeを再起動する。3. observeモードで利用し、`/jev-status`で記録を確認する。4. 有効化する場合は`/jev-on`を実行する。READMEでは`/jev-off`で戻せるとしている。

## 変更履歴

- 2026-12-26: 初回登録
