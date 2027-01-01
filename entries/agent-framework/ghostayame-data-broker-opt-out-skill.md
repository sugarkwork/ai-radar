---
name: "Data broker opt-out skill for Claude Desktop"
genre: "agent-framework"
url: "https://github.com/ghostayame/data-broker-opt-out-skill"
repo: "ghostayame/data-broker-opt-out-skill"
license: "MIT"
stars: 377
language: "unknown"
created: "2026-12-29"
updated: "2026-12-30"
forks: 50
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 26
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、削除の保証はなく、データが再収集される場合があります。CAPTCHAや法的証明などは利用者が対応します。Chrome連携は有料プランが必要で、メール連携の提供条件や機能はプロバイダー・プランにより異なります。元投稿の「送信には有料Claudeプランが必要」という説明は、READMEではChrome連携に限定して確認でき、メール連携全般の条件は一律には確認できません。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/RoundtableSpace/status/2138783510638788819"]
fetched_at: "2027-01-01T13:47:43.819215+00:00"
---

# Data broker opt-out skill for Claude Desktop

## 出来ること

- READMEの説明では、本人の氏名・市・州と対象カテゴリをもとに、個人情報を掲載しているpeople-searchサイト等を探し、各サイト向けの依頼文を作成します。Chromeとメール連携がある場合は、利用者の承認後に依頼を送信し、返信や確認リンクを追跡します。対応するブラウザーやメール連携がない場合は、リンクと貼り付け用の依頼文を提示し、利用者が送信できます。

## 目的・背景

- データブローカー等に掲載された個人情報の削除依頼を、検索・依頼文作成・送信・返信確認の段階に分けて進めるClaude Desktop用スキルです。READMEでは、削除を保証せず、データが再び収集されることがあるため数か月ごとの再確認を案内しています。

## 依存関係

- Claude Desktopと「Code execution and file creation」の有効化が必要です。サイト確認やフォーム入力を自動化するにはClaude in Chromeが必要で、READMEでは有料プランが必要とされています。メール送信・返信確認にはメールコネクターが推奨され、利用できる機能はプロバイダーやプランで異なります。

## 実行条件

- README記載の導入先はClaude Desktopです。リポジトリのReleasesから.skillファイルを取得してPluginsからアップロードするか、案内に従ってスキルをアップロードします。Chromeを使う場合は接続して開いたまま作業し、サイトごとの許可を求められることがあります。CAPTCHA、法的証明、利用規約への対応は利用者が行います。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. READMEの手順でスキルをClaude Desktopにアップロードして有効化する。2. 新しいチャットで「Help me find and remove my personal information from data brokers.」などと依頼する。3. 氏名・市・州と処理するカテゴリを指定する。4. 提示されたサイト、依頼文、送信先を確認し、Chrome・メール連携を使う場合は必要な接続と承認を行う。5. CAPTCHAや法的確認を自分で完了し、追跡情報を使って後から再開・確認する。

## 変更履歴

- 2027-01-01: 初回登録
