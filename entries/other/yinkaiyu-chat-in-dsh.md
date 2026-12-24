---
name: "chat-in-dsh"
genre: "other"
url: "https://github.com/YinkaiYu/chat-in-dsh"
repo: "YinkaiYu/chat-in-dsh"
license: "MIT"
stars: 58
language: "JavaScript"
created: "2026-11-18"
updated: "2026-12-13"
forks: 6
open_issues: 3
commits_30d: 51
commit_cadence: "daily"
commits_90d: 100
size_kb: 10950
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能説明・効果は作者による記述で、独立した動作確認は未実施。DeepSeek公式Web版に近い応答になること、公式サイトの利用制限を回避できること、検索・深度思考などの各機能が実際に利用できることは未検証。READMEではAPI経由の従量課金とされるが、料金・上限・アカウント条件の詳細はこの資料から確認できない。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/NFT_Chen/status/2123163607177593217"]
fetched_at: "2026-12-24T09:05:57.963630+00:00"
---

# chat-in-dsh

## 出来ること

- DeepSeek Harness（DSH）に独立したチャットパネルを追加し、DeepSeekのWeb版に似た画面・操作でチャットできます。READMEによると、DSHでログイン済みのDeepSeekアカウントを利用し、API経由でリクエストします。DeepSeek公式のchat-demoを基にし、会話検索、会話管理、長文貼り付けの添付化、音声入力・朗読、数式やMermaid図表などを実装したと作者は説明しています。

## 目的・背景

- 作者は、DSHが開発者向けのシステムプロンプトやツールを会話に含めるため、チャットや執筆でWeb版とは異なる応答になると説明しています。本プラグインは、独立パネルからWeb版に近い構成で利用する目的で作られています。応答の品質やWeb版との同等性は独立検証されていません。

## 依存関係

- READMEでは、DeepSeek Harness（DSH）のプラグイン機能を使って導入します。その他の依存パッケージやバージョン要件は、提供されたREADME本文から確認できません。

## 実行条件

- DSHに導入して有効化し、左側の「网页版」パネルから利用します。READMEによるとDSH内でログイン済みのDeepSeekアカウントを利用し、API経由のリクエストは課金対象です。APIの料金、利用上限、アカウントや支払い手段の詳細条件は確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- DSHの「插件」ページで「添加插件」を選び、`chat-in-dsh`またはリポジトリURLを入力してインストールします。インストール後に「立即启用」を押し、左側に追加された「网页版」パネルを開きます。DSHの会話は会話一覧から右クリックして「导入到网页版」を選ぶと複製して取り込めます。

## 変更履歴

- 2026-12-24: 初回登録
