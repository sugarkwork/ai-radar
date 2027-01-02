---
name: "Jev Chat for Twitch"
genre: "other"
url: "https://github.com/ethanplusai/jev-chat-for-twitch"
repo: "ethanplusai/jev-chat-for-twitch"
license: "MIT"
stars: 14
language: "JavaScript"
created: "2026-09-19"
updated: "2026-09-19"
forks: 2
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 29195
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係・実行条件。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/GitTrend0x/status/2138991298380009787"]
fetched_at: "2027-01-02T07:16:55.615009+00:00"
---

# Jev Chat for Twitch

## 出来ること

- Twitchのライブチャットを読み取り、Helpful、Questions、Funny、Feedback、Everything meaningful の意図別にメッセージを絞り込むChrome拡張です。READMEによると、表示する行は元のチャットメッセージで、書き換えや文章生成は行いません。既に取得したメッセージの意図を切り替えて並べ替える操作には追加料金がかからないと説明されています。

## 目的・背景

- ライブチャットのメッセージから、利用者が選んだ種類の内容を別の列に表示することを目的としています。READMEは、判定に応じて表示を絞れること、判定結果はメッセージの事実性を保証しないことを説明しています。

## 依存関係

- ChromeとTypeSafe APIキーが必要です。READMEにはビルド工程が不要とあり、開発時の依存関係はゼロと記載されています。利用時はメッセージ本文、ユーザー名、チャンネル名、ページタイトル、直近12件のメッセージ本文がTypeSafe APIへ送信されると説明されています。

## 実行条件

- README記載の対応ブラウザーはChromeのみで、Firefox版はありません。Chromeのデベロッパーモードで展開した拡張を読み込んで使います。利用者はTypeSafeに登録してAPIキーを作成し、利用料金をTypeSafeへ支払うとされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの手順は、GitHub Releasesから最新のZIPを取得して展開し、Chromeの `chrome://extensions` でデベロッパーモードを有効にして展開済みの `extension` フォルダーを読み込むことです。拡張の設定でTypeSafeキーを貼り付けて「Test key」を実行し、Twitchのライブチャンネルを再読み込みして意図チップを選びます。

## 変更履歴

- 2027-01-02: 初回登録
