---
name: "Anton"
genre: "agent-framework"
url: "https://github.com/mindsdb/anton"
repo: "mindsdb/anton"
license: "MIT"
stars: 756
language: "Python"
created: "2026-02-19"
updated: "2026-12-26"
forks: 126
open_issues: 60
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 100
size_kb: 34021
archived: false
flags: ["unverified"]
risk_notes: "メール整理などの機能・利用例と自己改善の効果はREADME上の説明であり、独立した実機検証はない。README添付本文はWindows scratchpad firewall節の途中で終わっているため、後続の実行条件や依存関係は確認できない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/bkdgiffug/status/2124678569825570987"]
fetched_at: "2026-12-27T06:42:21.321741+00:00"
---

# Anton

## 出来ること

- READMEでは、メール送信・整理、カレンダー管理、レポート作成、ワークフロー自動化、調査、データパイプライン試作などを自然言語の依頼から行うエージェントとして説明されている。Credential vault、隔離されたコード実行、複数層のメモリと継続学習、Web検索・取得ツールも主な機能として挙げている。これらはREADMEの機能説明であり、独立した性能検証ではない。

## 目的・背景

- READMEによるとAntonはMindsHub Coworkを支えるオープンソースのagentic harnessで、ターミナル単体でも利用できる。利用者が目標を伝え、エージェントが手順を組み立てて作業する構成として紹介されている。

## 依存関係

- READMEは、Anthropic・OpenAIのBYOK、MindsHub Model Router、汎用OpenAI互換エンドポイントへの対応を説明している。汎用OpenAI互換エンドポイントではWeb検索にExa.aiまたはBraveを選択して設定する。完全な依存一覧は添付README本文では確認できない。

## 実行条件

- README記載の単体CLI導入方法はmacOS/Linux向けのinstall.sh実行と、Windows PowerShell向けのinstall.ps1実行。導入後に `anton` を実行する。必要なOS別の詳細条件や依存バージョンは添付本文から確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順では、macOS/Linuxは `curl -sSf https://raw.githubusercontent.com/mindsdb/anton/main/install.sh | sh` を実行して `~/.local/bin` をPATHに追加する。WindowsはPowerShellで `irm https://raw.githubusercontent.com/mindsdb/anton/main/install.ps1 | iex` を実行する。導入後、ターミナルで `anton` を起動する。

## 変更履歴

- 2026-12-27: 初回登録
