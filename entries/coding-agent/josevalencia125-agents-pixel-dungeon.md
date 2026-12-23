---
name: "Agents Pixel Dungeon"
genre: "coding-agent"
url: "https://github.com/JoseValencia125/agents-pixel-dungeon"
repo: "JoseValencia125/agents-pixel-dungeon"
license: "MIT"
stars: 52
language: "Rust"
created: "2026-10-09"
updated: "2026-12-18"
forks: 8
open_issues: 2
commits_30d: 25
commit_cadence: "daily"
commits_90d: 100
size_kb: 48140
archived: false
flags: ["unverified"]
risk_notes: "自然言語の対応範囲はREADMEで確認できず不明。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/dextune/status/2122683679323693357"]
fetched_at: "2026-12-23T01:39:25.795447+00:00"
---

# Agents Pixel Dungeon

## 出来ること

- Herdr上で動作するコーディングエージェントを、macOS・Linux・Windowsのメニューバーまたはシステムトレイから確認するネイティブアプリ。エージェントの状態を部屋の表示で示し、チャットへの返信、許可要求の承認・拒否、新しいエージェントの起動ができる。通知、統合ターミナル、変更ファイルと差分の表示、ブランチのプルリクエストを開く機能もREADMEに記載されている。これらはREADMEに記載された機能で、独立した実機検証はしていない。

## 目的・背景

- 稼働中のHerdrエージェントを、ブラウザーやサーバーを使わずデスクトップ上で見守り、必要な応答や許可操作を行うためのアプリとして説明されている。

## 依存関係

- エージェントの表示にはHerdrが必要。LinuxではGTK 3、libxdo、ALSAが必要で、トレイアイコンにはlibayatana-appindicator3-1も必要とREADMEに記載。

## 実行条件

- README記載の条件は、macOSがApple siliconかつmacOS 13以降、Linuxがx86_64、Windowsがx86_64かつWindows 10 (1803以降) またはWindows 11。Herdr 0.9.xでテストしたとの記載がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式GitHub ReleasesからOSに合う配布物を取得する。macOSはZIPを展開してアプリをApplicationsへ移動、Linuxは `tar -xzf agents-pixel-dungeon-linux-x86_64.tar.gz` の後に `./agents-pixel-dungeon` を実行、WindowsはZIPを展開して `agents-pixel-dungeon.exe` を起動する。Linuxの追加ライブラリやWindowsの未署名ビルドに関する注意はREADMEのInstall節を参照。

## 変更履歴

- 2026-12-23: 初回登録
