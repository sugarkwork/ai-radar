---
name: "myMusic"
genre: "other"
url: "https://github.com/mytv-android/myMusic"
flags: ["unverified"]
risk_notes: "機能説明は作者によるREADMEの記載に基づく。独立した実機検証は未実施。各音楽プラットフォームの利用条件やアカウント要件は、READMEに記載された範囲を超えて確認していない。"
repo: "mytv-android/myMusic"
stars: 975
forks: 73
open_issues: 0
size_kb: 37628
language: "Kotlin"
created: "2026-10-19"
updated: "2027-01-02"
archived: false
license: "AGPL-3.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/fhwofjow51260/status/2129919391412162622"]
fetched_at: "2027-01-02T10:31:11.606541+00:00"
---

# myMusic

## 出来ること

- Android向けの音楽クライアント。公式READMEによると、複数プラットフォームの検索・再生と音源切替、本地音楽、歌詞表示、ダウンロード、NavidromeなどSubsonic互換サーバー、洛雪音楽のカスタム音源に対応する。プレイリストはGitHub Gist、Gitee、WebDAVと同期できる。スマートフォン、タブレット、折りたたみ端末、テレビに対応し、テレビのリモコン操作も想定されている。

## 目的・背景

- Android端末で音楽を検索・再生し、ローカル音楽や複数の音源、音楽サーバーをまとめて扱うクライアントとして公開されている。プラットフォーム機能にはmusic-libを利用し、READMEではプラットフォーム層をネイティブ実装へ移植したと説明している。

## 依存関係

- READMEには音楽プラットフォーム機能の基盤としてmusic-lib（AGPL-3.0）が記載されている。また、汽水音乐の会員向け全曲署名サービスは別プロジェクトのSodaMが提供すると明記されている。

## 実行条件

- 公式READMEに記載された対象はAndroid 6.0以上。スマートフォン、タブレット、折りたたみ端末、テレビを想定している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEはアプリ内の「设置 › 音乐源」から洛雪音楽のカスタム音源スクリプトをオンラインまたはローカルファイルで追加できると説明している。追加後は統合された洛雪音源として再生元の切替に参加する。READMEは、信頼できるスクリプトのみを読み込むよう注意している。

## 変更履歴

- 2027-01-02: 初回登録
