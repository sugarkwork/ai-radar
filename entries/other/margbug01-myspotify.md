---
name: "MySpotify"
genre: "other"
url: "https://github.com/margbug01/MySpotify"
repo: "margbug01/MySpotify"
license: "AGPL-3.0"
stars: 516
language: "Go"
created: "2026-10-26"
updated: "2026-12-26"
forks: 42
open_issues: 4
commits_30d: 79
commit_cadence: "daily"
commits_90d: 100
size_kb: 17481
archived: false
flags: ["unverified"]
risk_notes: "Linux版は実験版です。Intel Mac版はクロスコンパイルとパッケージ確認済みですが、サインイン、音楽・MV再生、アプリ内更新は実機未確認とREADMEに記載されています。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/fhwofjow51260/status/2125567549270380629"]
fetched_at: "2026-12-28T20:58:44.746309+00:00"
---

# MySpotify

## 出来ること

- 公式READMEでは、Spotifyのデスクトップクライアントとして、歌詞表示、MV・動画ポッドキャスト再生、検索やプレイリスト等の利用、スマートフォンとの再生引き継ぎ（実験機能）を紹介しています。無料アカウントでの全曲再生や追跡なし等もREADMEの説明です。これらは独立した動作確認ではありません。

## 目的・背景

- READMEは、Webページを枠内に表示する方式ではなく、MyGoで描画するネイティブインターフェースを特徴として説明しています。SpotifyのWebプレイヤーと同様の再生経路を使うとの説明もあります。

## 依存関係

- WindowsではWebView2ランタイムが必要です。READMEによるとWindows 11には含まれ、Windows 10でも多くの環境に導入済みです。Spotify、Gravatar、歌詞取得用のNetEase Cloud MusicとLRCLIB等への接続が記載されています。

## 実行条件

- README記載の対象はWindows 10/11、macOS（Apple siliconおよび実験的なIntel版）、実験的なLinux版（.deb / .tar.gz）です。macOSアプリは未公証、Windows実行ファイルは未署名と説明されています。

対応言語: READMEに記載されたインターフェース言語は簡体字中国語、繁体字中国語、英語、イタリア語、日本語です。（出典: https://github.com/margbug01/MySpotify）
日本語対応: インターフェースは日本語に対応するとREADMEに記載されています。楽曲名、アーティスト名、歌詞は原文のままと説明されています。（出典: https://github.com/margbug01/MySpotify）

## 最短手順

- Windowsは公式Releasesから該当するZIPを取得して展開し、MySpotify.exeを起動します。macOSはCPUに合うDMGを取得し、アプリケーションへドラッグします。初回起動時に表示されるOSの保護・セキュリティ画面について、READMEに案内があります。

## 変更履歴

- 2026-12-28: 初回登録
