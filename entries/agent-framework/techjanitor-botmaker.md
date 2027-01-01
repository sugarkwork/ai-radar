---
name: "botmaker"
genre: "agent-framework"
url: "https://github.com/techjanitor/botmaker"
repo: "techjanitor/botmaker"
license: "MIT"
stars: 290
language: "Python"
created: "2026-09-01"
updated: "2026-09-01"
forks: 15
open_issues: 2
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 33
archived: false
flags: ["unverified"]
risk_notes: "手順と効果はREADMEの記述に基づきます。独立した実行確認や再現性の確認はしていません。2つ以上のモデルプロバイダーとHermes CLIなど、記載された前提条件が必要です。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/GitTrend0x/status/2137760617335328936"]
fetched_at: "2027-01-01T09:28:28.720517+00:00"
---

# botmaker

## 出来ること

- Hermes Agent向けのスキルとSOULを使い、専門Botの作成を案内します。README記載の流れは、利用者への聞き取り、1画面のSOUL案、人間の承認、`--no-skills`を使ったプロファイル作成、モデルの独立性設定、子Bot自身のチャットでの認定、認定後の記録です。共有スキルをファイル単位のシンボリックリンクで接続するスクリプトと、ドキュメントのずれを確認するスクリプトも含まれます。

## 目的・背景

- READMEでは、SOULのコピーだけでは専門Botとしての独立性や実務上の制約が定まらないとして、役割・モデル経路・認定・記録を含む作成手順を提示しています。これは作者が説明する設計意図であり、独立した効果測定ではありません。

## 依存関係

- README記載の前提は、既定プロファイルが使えるHermes CLI、少なくとも2つのモデルプロバイダー、Bot群のドキュメント置き場です。Honchoメモリープロバイダーは任意です。

## 実行条件

- READMEの手順はHermesのプロファイル、スキル、設定コマンドを利用します。共有スキルのリンクについて、READMEはPython 3.11ではディレクトリシンボリックリンクがHermesのスキル検出に見えないため、ファイル単位のリンクを使うと説明しています。OS全般の対応範囲はREADMEに明記されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの導入手順では、まず`botmaker`名のCLIエイリアス衝突を確認し、スキルツリーを`~/.hermes/skills/autonomous-ai-agents/botmaker`へコピーします。次に`hermes profile create botmaker --no-skills`でプロファイルを作り、プロバイダーとモデルを設定して継承された`model.base_url`と`model.api_key`を解除し、モデル設定を確認します。SOULのプレースホルダーを埋めて配置し、付属リンカでスキルを接続します。最後に、曖昧な依頼で質問を返すことと、具体的な依頼で承認前の草案に止まることをチャットで確認し、ドリフト検出スクリプトを実行する手順です。

## 変更履歴

- 2027-01-01: 初回登録
