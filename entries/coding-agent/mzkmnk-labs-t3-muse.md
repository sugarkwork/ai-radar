---
name: "t3-muse"
genre: "coding-agent"
url: "https://github.com/mzkmnk-labs/t3-muse"
repo: "mzkmnk-labs/t3-muse"
license: "MIT"
stars: 18
language: "Python"
created: "2026-11-07"
updated: "2026-12-27"
forks: 2
open_issues: 0
commits_30d: 11
commit_cadence: "weekly"
commits_90d: 57
size_kb: 59761
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/studio_yebisu/status/2136961297199853802"]
fetched_at: "2026-12-27T15:34:38.546600+00:00"
---

# t3-muse

## 出来ること

- Museがチャットで作業を管理し、T3 Codeが実装を行います。T3 Connect MCP経由でスレッドを読み、権限があれば作業を開始・送信できます。Mac側のファイルメールボックスブリッジは、状態確認、質問や承認への回答の中継、MCP利用不能時のフォールバックを担います。Gadget通知を受けて進捗を確認します。

## 目的・背景

- READMEによると、公式MCPは質問への回答に対応しますが権限承認には対応せず、直接のデータベースアクセスもありません。そのため、承認を中継する`t3a.py`と、状態を読み取り専用で確認する`t3r.py`を含むブリッジを用意しています。通知がない場合、Museは利用者が更新を尋ねたときにのみ進捗を報告します。

## 依存関係

- README記載の手動セットアップ条件はNode.js 24以降、npm/npx、システムPython 3.9以降、T3 Codeデスクトップを利用するMacです。Gadget通知には利用者自身のSDKトークン、Muse phone appとのペアリング、`musegadget`の稼働が必要です。

## 実行条件

- READMEのv2.0.0手動セットアップでは、Macの自分のログインでT3 Codeデスクトップを開き、`npx @mzkmnk-labs/t3-muse@2.0.0 install`をsudoなしで実行します。Linuxは公式Gadgetクライアントの対応プラットフォームと説明されています。macOSでの通知配信は非公式ビルドまたは互換サービスを使うと記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Museに「Read https://raw.githubusercontent.com/mzkmnk-labs/t3-muse/main/setup.md and set up t3-muse for me.」と依頼する方法がREADMEに案内されています。手動の場合はT3 Codeデスクトップを開き、Node.js 24以降、npm/npx、システムPython 3.9以降を用意して、`npx @mzkmnk-labs/t3-muse@2.0.0 install`を実行します。READMEは通知設定も必須としており、通知が届かないと自動の進捗報告は行われません。

## 変更履歴

- 2026-12-27: 初回登録
