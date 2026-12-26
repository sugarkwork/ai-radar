---
name: "Go Music DL"
genre: "other"
url: "https://github.com/guohuiyuan/go-music-dl"
repo: "guohuiyuan/go-music-dl"
license: "AGPL-3.0"
stars: 7797
language: "Go"
created: "2026-01-18"
updated: "2026-12-26"
forks: 738
open_issues: 38
commits_30d: 71
commit_cadence: "daily"
commits_90d: 100
size_kb: 17026
archived: false
flags: ["unverified"]
risk_notes: "README describes access to music from multiple services, but the supplied materials do not establish the rights or availability conditions for each source or item. Treat download availability and audio quality as unverified; follow applicable service terms and rights. The README warns that the AI/player interface has no authentication by default and says not to expose the service directly to the public internet."
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/0xGky/status/2133025570036609323"]
fetched_at: "2026-12-26T05:50:56.729391+00:00"
---

# Go Music DL

## 出来ること

- Web、TUI、デスクトップで音楽の検索・再生・ダウンロードを扱い、単曲、プレイリスト、アルバム、ランキング、本地音楽に対応するとREADMEに記載されています。READMEは複数サービスの検索、歌詞・カバー画像の取得、対応サービスでの高音質音源取得も説明していますが、各サービス・楽曲での利用可否や音質は独立確認していません。AI向けHTTPインターフェースから、開いているWebプレイヤーの再生、停止、曲送り、シーク、音量などを操作できます。

## 目的・背景

- READMEは、音楽サービスごとにアプリを切り替える手間をまとめて扱うことを目的として説明しています。これは作者の説明であり、利便性や効果を独立評価したものではありません。

## 依存関係

- 提示されたREADME抜粋では、実行時の依存関係を網羅した記載を確認できません。Docker利用時はComposeファイルとイメージで起動できるとREADMEにあります。Android版にはFFmpegが内蔵されるとの記載があります。

## 実行条件

- README記載の配布対象はWindows、macOS、Linux、Android、iOSです。Web/TUIはバイナリから起動でき、Docker Composeでの起動手順も掲載されています。iOSの未署名IPAはインストール前に署名が必要で、xtoolをLinux、Windows（WSL 2）、macOSで使う手順が示されています。Webの設定変更やCookie操作には管理者アカウントが必要とされています。AIプレイヤー操作にはページを開いておく必要があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- デスクトップ・モバイルはREADMEのOS/CPUに合うReleases配布物を選びます。Webは `./music-dl web`、TUI検索は `./music-dl -k "周杰伦"`、Docker Composeは `docker compose up -d --pull always --remove-orphans` で起動する例があります。AIプレイヤー操作はWebページを開いた状態で、README記載の `/api/ai/player/command` 等へHTTPリクエストを送ります。READMEはこのインターフェースが既定で認証なしと明記し、公衆インターネットへ直接公開しないよう注意しています。

## 変更履歴

- 2026-12-26: 初回登録
