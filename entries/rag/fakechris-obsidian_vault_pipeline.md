---
name: "OVP2 — grounded knowledge for your Obsidian vault"
genre: "rag"
url: "https://github.com/fakechris/obsidian_vault_pipeline"
repo: "fakechris/obsidian_vault_pipeline"
license: "Apache-2.0"
stars: 175
language: "Rust"
created: "2026-04-03"
updated: "2026-11-17"
forks: 18
open_issues: 2
commits_30d: 21
commit_cadence: "daily"
commits_90d: 100
size_kb: 25947
archived: false
flags: ["unverified"]
risk_notes: "READMEの提供範囲が末尾で途切れているため、依存関係や実行条件の詳細は確認できません。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/bkdgiffug/status/2119488118667575512"]
fetched_at: "2026-11-22T14:08:41.452625+00:00"
---

# OVP2 — grounded knowledge for your Obsidian vault

> 出典の確認日時: 2026-11-22 14:08 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- READMEによると、Obsidian保管庫に保存した資料を処理し、資料中の引用と行番号に結び付いた記憶カードや複数資料にまたがる主張を作成します。ポータルでは資料・主張の閲覧、全文検索、自然言語での質問と番号付き引用の確認ができます。CLIやエディター向けstdio MCPも案内されています。これらはREADMEに記載された機能で、独立した実機検証はしていません。

## 目的・背景

- READMEでは、元資料は書き換えず、証拠を指せない主張は永続的な知識として残さない設計を掲げています。検索・グラフ・質問機能は記録から再構築できる表示と説明されています。

## 依存関係

- READMEでは、ライブ処理や質問にLLM認証情報が必要とされています。処理テキストは設定したAPIキーのプロバイダーまたはローカルエンドポイントに送信され、キーがなければオフライン／リプレイのみと記載されています。詳細なソフトウェア依存関係は提供されたREADME範囲では確認できません。

## 実行条件

- README記載の例では、保管庫のパスを指定して `ovp2 daily --vault-root ~/Documents/my-vault --client live` を実行し、ポータルは `ovp2 serve --vault-root ~/Documents/my-vault` で起動します。CLIの事前ビルド配布はmacOS arm64とLinux x64向けと記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick startに従い、ライブ処理やAskに使うLLM認証情報を保管庫の `.ovp/providers.toml` に設定し、まず `ovp2 daily --vault-root ~/Documents/my-vault --client live` を実行します。必要なら `--dry-run` を先に試す手順も案内されています。ポータルは `ovp2 serve --vault-root ~/Documents/my-vault` で起動します。

## 変更履歴

- 2026-12-05: 初回登録
