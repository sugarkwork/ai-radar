---
name: "pi-telegram"
genre: "coding-agent"
url: "https://github.com/badlogic/pi-telegram"
repo: "badlogic/pi-telegram"
license: "unknown"
language: "TypeScript"
created: "2026-04-04"
updated: "2026-04-04"
forks: 151
open_issues: 19
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 4809
archived: false
stars: 327
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/GitTrend0x/status/2137806041278492698"]
fetched_at: "2027-01-01T08:29:25.049886+00:00"
---

# pi-telegram

## 出来ること

- TelegramのDMをpiのセッションに接続し、メッセージをpiへ転送できます。画像・アルバム・ファイルを受信してローカルパスをプロンプトに含め、画像はpiへの画像入力として転送します。piが`telegram_attach`ツールを呼ぶと、生成したファイルを次の返信に添付できます。生成中のテキストはTelegramへストリーミング表示されます。

## 目的・背景

- READMEでは、piをTelegram DMから利用するためのブリッジとして説明されています。接続はセッション単位で、同じボットには一度に1つのpiセッションだけを接続するよう案内されています。

## 依存関係

- READMEの導入手順はpiの拡張としてGitからインストールする方法を示しています。Telegramボットの作成にはBotFatherとボットトークンが必要です。その他の依存関係はREADMEに記載されていません。

## 実行条件

- piのセッションで拡張を接続して使います。READMEにはOS、piのバージョン、Node.jsなどの実行環境条件は記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pi install git:github.com/badlogic/pi-telegram`でインストールします（単発実行は`pi -e git:github.com/badlogic/pi-telegram`）。
2. Telegramで@BotFatherを開き、`/newbot`を実行してボットを作成し、トークンを取得します。
3. piで`/telegram-setup`を実行し、トークンを入力します。
4. 利用するpiセッションで`/telegram-connect`を実行します。
5. TelegramでボットとのDMを開いて`/start`を送信します。最初にDMしたユーザーが許可ユーザーになります。

切断は`/telegram-disconnect`、状態確認は`/telegram-status`です。

## 変更履歴

- 2027-01-01: 初回登録
