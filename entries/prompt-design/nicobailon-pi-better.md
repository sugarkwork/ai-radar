---
name: "pi-better"
genre: "prompt-design"
url: "https://github.com/nicobailon/pi-better"
repo: "nicobailon/pi-better"
license: "MIT"
stars: 154
language: "TypeScript"
created: "2026-11-08"
updated: "2026-11-13"
forks: 12
open_issues: 2
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 32
size_kb: 142
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・実行条件。"
type: "repo"
added: "2026-12-13"
first_seen: "2026-12-13"
sources: ["https://x.com/GitTrend0x/status/2121498390328398194"]
fetched_at: "2026-12-13T23:27:19.626182+00:00"
---

# pi-better

## 出来ること

- READMEによると、`/better`は依頼文を、専門家が行う作業・参照する一次資料・使う手法やツール・結果の確認方法を含むプロンプトに書き直し、実行前に入力欄へ置きます。読み取り専用ヘルパーがプロジェクトのコード、ファイル、ログを調べると説明されています。`/better-boomerang`は調査と書き直しをチャット内で行い、会話を実行前の位置に戻して、書き直した文を`/tree`に残すとされています。これらはREADMEに記された機能説明です。

## 目的・背景

- READMEは、依頼文を単に言い換えるのではなく、専門家が追加で行うこと、元資料、具体的な方法、モデル以外による結果確認を明らかにする「Depth」プロンプトを基礎にしたと説明しています。

## 依存関係

- READMEでは、`/better`のヘルパーはチャットのモデル、thinking level、ツール、システムプロンプトを使うと説明されています。別のモデルまたはthinking levelを設定する例も掲載されています。

## 実行条件

- README記載のインストール手順は`pi install npm:pi-better`の実行後に`/reload`またはPiの再起動です。開発用にはリポジトリを`~/.pi/agent/extensions/pi-better`へ配置する方法が記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pi install npm:pi-better`を実行します。
2. `/reload`を実行するかPiを再起動します。
3. `/better make the error messages clearer`のように、`/better`の後ろに依頼を書きます。書き直されたプロンプトが入力欄に表示され、内容を確認・編集してから送信します。READMEには、設定ファイルの`better`キーに`model`または`thinking`を指定する例もあります。

## 変更履歴

- 2026-12-13: 初回登録
