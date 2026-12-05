---
name: "Agentero × DeepSeek Harness"
genre: "agent-framework"
url: "https://github.com/poco-ai/agentero-dsh-plugin"
repo: "poco-ai/agentero-dsh-plugin"
license: "unknown"
stars: 249
language: "TypeScript"
created: "2026-10-30"
updated: "2026-11-20"
forks: 12
open_issues: 4
commits_30d: 95
commit_cadence: "daily"
commits_90d: 95
size_kb: 3561
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/NFT_Chen/status/2119436949002109200"]
fetched_at: "2026-11-22T13:15:22.748066+00:00"
---

# Agentero × DeepSeek Harness

> 出典の確認日時: 2026-11-22 13:14 UTC ～ 2026-11-22 13:15 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- Agenteroの文献庫、ノート、PDF閲覧機能をDeepSeek Harness（dsh）内で利用するプラグイン。文献の検索・タグ付け・インポート、PDFの閲覧・検索・ハイライト・注釈、選択箇所の翻訳や対話への追加ができる。dshで設定したDeepSeekモデルを使う全文翻訳、Agentによる文献・ノートの検索やノート作成にも対応するとREADMEは説明している。

## 目的・背景

- 論文を読みながらAgentと同じ画面で調査・議論し、結論をノートに整理するための連携プラグイン。資料はローカルのAgentero Vaultに保持し、Agenteroデスクトップ版と共有するとREADMEに記載されている。

## 依存関係

- README記載の必要条件はdsh 0.2.x、Node.js 24.9以降、Agentero Vault、Agentero CLI。全文翻訳にはdshで設定するDeepSeekモデルを使う。

## 実行条件

- Node.js 24.9以降と必要条件を用意し、`dsh plugin --profile web add agentero-dsh`で導入、`dsh web --no-open`で起動する。表示されたURLを開き、サイドバーの「プラグイン」から`agentero-dsh`を有効化して設定する。CLIは設定画面からGitHub Release版を導入するか、既存CLIを利用できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Agentero VaultとCLIを用意する。
2. `dsh plugin --profile web add agentero-dsh`を実行する。
3. `dsh web --no-open`で起動し、端末に表示されたURLを開く。
4. サイドバーの「プラグイン」で`agentero-dsh`を開き、`agentero-host`の設定からCLIとVaultを指定する。

## 変更履歴

- 2026-12-05: 初回登録
