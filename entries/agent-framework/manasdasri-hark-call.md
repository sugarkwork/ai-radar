---
name: "hark-call"
genre: "agent-framework"
url: "https://github.com/ManasDasri/hark-call"
repo: "ManasDasri/hark-call"
license: "MIT"
stars: 8
language: "JavaScript"
created: "2026-10-09"
updated: "2026-10-09"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 6
archived: false
flags: ["unverified"]
risk_notes: "Twilioの通話料金や無料トライアル後の費用は、添付READMEだけでは確定できない。READMEの「無料で実行」はApps Script上で動くことを指す記述で、通話費用が恒常的に無料であることの根拠にはならない。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/Chenfacai0/status/2138521786081829365"]
fetched_at: "2026-12-31T21:59:54.412902+00:00"
---

# hark-call

## 出来ること

- Google Calendar上の予定を通話リマインダーとして扱い、予定時刻にTwilioから電話して予定の説明文を読み上げる。応答がない、拒否された、または留守番電話と判定された場合は最大3回まで再試行する。Google Apps Scriptの毎分トリガーで動作し、PCが停止中でも実行できるとREADMEは説明している。

## 目的・背景

- AIアシスタントが作成したGoogle Calendarの予定を、通常の通知ではなく電話で知らせる仕組み。任意のエージェントについては、Google Calendarイベントを作成できることが利用条件として記載されている。

## 依存関係

- Google Apps Script、Google Calendar、Twilioを使用する。READMEでは単一の `src/Code.gs` ファイルで、依存パッケージ、Webhook、公開URLは不要としている。CLIで配置する場合は任意で `@google/clasp` を使う手順もある。

## 実行条件

- Googleアカウント上でApps Scriptを設定し、TwilioのVoice対応電話番号、Account SID、Auth Token、発信先電話番号をスクリプトプロパティに設定する。必要に応じてカレンダーIDも指定する。TwilioのGeo permissionsで対象国を許可し、トライアルアカウントでは発信先をVerified Caller IDsに追加する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. TwilioでVoice対応番号を取得し、Geo permissionsと必要な発信先確認を設定する。2. Google Apps Scriptで新規プロジェクトを作り、リポジトリの `src/Code.gs` を貼り付ける。3. `TWILIO_SID`、`TWILIO_TOKEN`、`TWILIO_FROM`、`MY_PHONE` などのスクリプトプロパティを設定する。4. `testCall` を実行して権限を承認し、試験通話を行う。5. `setup` を一度実行して毎分トリガーを開始する。

## 変更履歴

- 2026-12-31: 初回登録
