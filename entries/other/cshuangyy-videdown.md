---
name: "Videdown"
genre: "other"
url: "https://github.com/cshuangyy/videdown"
repo: "cshuangyy/videdown"
license: "MIT"
stars: 2480
language: "TypeScript"
created: "2026-04-14"
updated: "2026-11-25"
forks: 263
open_issues: 87
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 895
archived: false
flags: ["unverified"]
risk_notes: "1000+サイト対応や個別サービスでの動作はREADME上の作者側の説明で、各サービスの現時点での動作は独立確認していない。READMEは開発中としている。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/ruyi3699/status/2133308937042801013"]
fetched_at: "2026-12-25T18:33:25.924683+00:00"
---

# Videdown

## 出来ること

- READMEでは、yt-dlpを使って動画・音声をダウンロードし、動画の画質や形式を選択できるほか、音声のみのダウンロード、Cookieの取り込み、ダウンロードの一時停止・再開・再試行、進捗表示に対応すると説明している。YouTube、抖音、Bilibili、小紅書、Instagramなどを例示し、1000以上のサイトに対応するとしている。

## 目的・背景

- 動画リンクを貼り付けて解析し、画質・形式を選んでダウンロードするデスクトップツール。READMEはElectron製で、yt-dlpをダウンロードエンジンとして使うと説明している。

## 依存関係

- READMEのソースビルド手順ではyt-dlpとffmpegが必要とされ、プロジェクト依存関係の導入にpnpm installを案内している。技術スタックとしてElectron、Vue 3、TypeScript、Tailwind CSS、yt-dlp、FFmpegを挙げている。

## 実行条件

- READMEはWindows向けにセットアップ用.exeのダウンロードを案内している。ソースからの実行・ビルド手順としてpnpm devとpnpm buildを示し、macOS/Linuxではパッケージマネージャーによるyt-dlpとffmpegの導入例を掲載している。個別OS向けの配布版や動作確認条件はREADMEから確定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 動画URLをアプリに貼り付ける。2. 「解析」を押す。3. 画質と形式を選ぶ。4. 「ダウンロード」を押す。ログインが必要な動画では、Cookieをエクスポートしてアプリ設定から取り込む方法もREADMEに記載されている。

## 変更履歴

- 2026-12-25: 初回登録
