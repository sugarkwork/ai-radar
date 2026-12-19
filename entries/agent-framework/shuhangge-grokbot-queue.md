---
name: "gbq (grokbot-queue)"
genre: "agent-framework"
url: "https://github.com/ShuhangGe/grokbot-queue"
repo: "ShuhangGe/grokbot-queue"
license: "MIT"
stars: 32
language: "Shell"
created: "2026-08-29"
updated: "2026-11-24"
forks: 7
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 255
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-19"
first_seen: "2026-12-19"
sources: ["https://x.com/Bober_smart/status/2121961401363169571"]
fetched_at: "2026-12-19T06:18:26.180633+00:00"
---

# gbq (grokbot-queue)

## 出来ること

- Grok Botデスクトップアプリを介して複数のBotにタスクを並行して割り当て、結果を収集するCLIツール。`gbq ask`、`send`、`run`、`submit`、`dispatch`、`collect`などのコマンドを提供します。READMEでは、タスクの投入・回収にSSH、Botの起動にElectron CDPを使う構成と説明されています。

## 目的・背景

- READMEによると、各Botの作業はクラウド側のマシンで実行し、ローカルではElectron UIを使う設計です。作者は2-Bot構成でのメモリ使用量や処理時間の測定値を記載していますが、これらはREADME上の作者報告です。

## 依存関係

- README記載の前提は、Grok Botデスクトップアプリ、両端で同じアカウントに接続したTailscale、ローカルの`ssh`、`node`、`python3`、`curl`、`lsof`です。

## 実行条件

- READMEでは、Linuxノードを含むTailscale環境と、起動中のGrok Botデスクトップアプリが必要とされています。初回セットアップ時、クラウドマシンには`sshd`がないため、ウィザードが表示するコマンドをBotに貼り付けてから`gbq setup`を再実行する手順です。Botはマシンを共有し、デスクトップアプリ終了時にはSSHとCDPの両経路が停止すると説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick startに沿って、リポジトリをcloneし、`bin/gbq`に実行権限を付け、`~/gbq/bin`をPATHに追加します。その後、`gbq setup`、`gbq doctor`、`gbq bots`を実行し、`gbq ask -b <bot> '質問'`で問い合わせます。初回のSSH設定で停止する場合は、表示されたコマンドをBotに貼り付けてセットアップを再実行します。機密情報を扱う前にREADMEが案内する`SECURITY.md`を確認してください。

## 変更履歴

- 2026-12-19: 初回登録
