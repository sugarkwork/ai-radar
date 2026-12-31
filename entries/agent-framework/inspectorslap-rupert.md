---
name: "Rupert"
genre: "agent-framework"
url: "https://github.com/inspectorSlap/Rupert"
repo: "inspectorSlap/Rupert"
license: "Apache-2.0"
stars: 17
language: "TypeScript"
created: "2026-12-27"
updated: "2026-12-30"
forks: 2
open_issues: 0
commits_30d: 67
commit_cadence: "daily"
commits_90d: 67
size_kb: 48473
archived: false
flags: ["unverified"]
risk_notes: "作者による利用事例や効果の説明は独立検証されていない。デモではエージェント、データベース、メッセージ連携は動作するが、回答はスクリプトで生成され、モデルは接続されない。実際のモデル応答には利用者自身のキーが必要。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/twryunosuke/status/2138480841609376079"]
fetched_at: "2026-12-31T09:35:54.726139+00:00"
---

# Rupert

## 出来ること

- 個人用のAIエージェント群を構築するオープンソースの枠組み。READMEでは、Life（信号の監視や調査）、PM（メールや記録からのチケット化、返信下書き）、Home（買い物計画など）、Otto（子どもの予定や活動）、Exchange（エージェント間の接続とメッセージ振り分け）を同梱エージェントとして紹介している。各エージェントは任意で単独または組み合わせて利用・拡張できる。

## 目的・背景

- 作者は、クライアント依頼やチケットの仕分けを支援するためにRupertを作り始めたと説明している。利用者が各エージェントの担当範囲、ツール、アクセス権を決め、自分のアカウント上で動かす設計としている。

## 依存関係

- デモの実行にはNode 22、Java 21、Firebase CLIが必要。実モデルを使う場合は利用者自身のキーを使うとREADMEにある。

## 実行条件

- README記載のデモはローカルコンピューターで、作り物のデータを使って実行する。アカウントやキーは不要。デモは不足ツールを知らせ、残りをインストールして制御ページのアドレスを表示する。Ctrl+Cで停止するとデータを削除すると説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：
```sh
git clone https://github.com/inspectorSlap/Rupert.git
cd Rupert
npm run demo
```
制御ページで「Wake up」を押すと朝のカードが送られる。クライアントメールの例を送ると、チケット化され返信下書きが作られる。独自エージェントの追加案内は `agents/exchange/README.md#add-an-agent` にある。

## 変更履歴

- 2026-12-31: 初回登録
