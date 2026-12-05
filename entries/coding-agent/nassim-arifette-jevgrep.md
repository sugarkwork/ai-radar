---
name: "JevGrep"
genre: "coding-agent"
url: "https://github.com/nassim-arifette/jevgrep"
repo: "nassim-arifette/jevgrep"
license: "MIT"
stars: 118
language: "TypeScript"
created: "2026-09-20"
updated: "2026-11-24"
forks: 12
open_issues: 2
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 14373
archived: false
flags: ["unverified"]
risk_notes: "README記載のベンチマーク値は作者による報告で、独立検証は未確認。過去の測定値は現在の変更を反映していない場合がある。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/GitTrend0x/status/2125220584623640879"]
fetched_at: "2026-11-25T17:27:30.332016+00:00"
---

# JevGrep

> 出典の確認日時: 2026-11-25 17:26 UTC ～ 2026-11-25 17:27 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- コードの動作を自然言語で質問すると、関連するソースコードの抜粋をファイルパス・行番号・スコアとともに返す。ターミナルから利用でき、Claude Code、CodexなどのMCPクライアントにも追加できる。READMEによると、検索対象の抜粋を外部へ送る前にリポジトリの利用者が許可し、送信対象を確認できる。

## 目的・背景

- 関数名など検索語が分からない場合に、コードが何をするかの説明から該当箇所を探す用途。READMEには、複数のリポジトリ・質問を使った検索評価が掲載されている。作者の報告では、ベンチマークは小規模な質問セットでの単回測定を含み、現行の変更に対して再実行されていないものもある。

## 依存関係

- Node.js 24以上と、対応プロバイダーのAPIキーが必要。READMEに記載されたプロバイダーはTypeSafe AI、Vercel AI Gateway、OpenRouter。

## 実行条件

- README記載の方法ではnpmからグローバルインストールし、`jevgrep init --global`でプロバイダーとキーを設定する。検索するリポジトリで`jevgrep init`を実行して許可設定を行い、`jevgrep search --query "質問"`で検索する。送信前に対象ファイルを確認する場合は`jevgrep inspect`を使う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Node.js 24以上を用意し、`npm install -g @nassim-arifette/jevgrep`を実行する。2. `jevgrep init --global`でプロバイダーとAPIキーを設定する。3. 対象リポジトリで`jevgrep init`を実行し、必要に応じて`jevgrep inspect`で送信対象を確認する。4. `jevgrep search --query "Where is session expiry handled?"`のように質問する。

## 変更履歴

- 2026-12-05: 初回登録
