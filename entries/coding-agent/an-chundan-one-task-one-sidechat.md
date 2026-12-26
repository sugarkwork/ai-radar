---
name: "One Task, One Side Chat（一事一旁聊）"
genre: "coding-agent"
url: "https://github.com/An-chundan/one-task-one-sidechat"
repo: "An-chundan/one-task-one-sidechat"
license: "MIT"
stars: 0
language: "unknown"
created: "2026-12-25"
updated: "2026-12-25"
forks: 0
open_issues: 0
commits_30d: 19
commit_cadence: "weekly"
commits_90d: 19
size_kb: 184
archived: false
flags: ["unverified"]
risk_notes: "旁聊の自動作成・振り分け、台帳管理、記載された検証手順の実用性は独立確認していません。READMEに記載された作者の説明として掲載します。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/yttySs/status/2136643134977355999"]
fetched_at: "2026-12-26T20:59:40.338400+00:00"
---

# One Task, One Side Chat（一事一旁聊）

## 出来ること

- READMEの説明では、助手が作業をプロジェクト単位の旁聊へ振り分け、目的・制約・決定事項・作業状況などの引き継ぎ要約を渡します。単純な質問は現在の対話に残し、作業結果の要約を依頼元へ戻す運用も定めています。

## 目的・背景

- 作者は、複数の案件や長い履歴が一つの対話に蓄積すると、助手が要点を取り違えたり、同じ質問を繰り返したりする問題への対策として、一つのプロジェクトを一つの旁聊で扱う方針を説明しています。これはREADMEに記載された作者の説明です。

## 依存関係

- READMEでは、Agent Skills形式（name / description のfrontmatterを持つSKILL.md）に対応する助手の技能ディレクトリへ、フォルダー全体を配置する方法を案内しています。旁聊機能のない環境向けには、新規対話と引き継ぎ要約、PROJECT.mdを使う代替運用も記載されています。

## 実行条件

- 例としてMuseのカスタム技能ディレクトリへの配置先が示されています。旁聊の自動利用には対応する助手側の機能が関係し、旁聊機能がない場合はREADME記載の代替運用を使います。特定のOSや必要な外部依存関係はREADMEに明記されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリのone-task-one-sidechat/フォルダー全体を、利用する助手の技能ディレクトリへ配置します。READMEは、導入後に多段階の作業を依頼し、助手が旁聊を作成して引き継ぎ要約を渡すか試す確認方法を案内しています。作者は履歴整理や各種台帳の維持、動作検証もルールに含めていますが、実際の動作は独立確認していません。

## 変更履歴

- 2026-12-26: 初回登録
