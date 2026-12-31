---
name: "LibreFileNow"
genre: "other"
url: "https://github.com/loganknox/librefilenow"
repo: "loganknox/librefilenow"
license: "GPL-3.0"
stars: 170
language: "Rust"
created: "2026-12-25"
updated: "2026-12-29"
forks: 14
open_issues: 5
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 19487
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿は複数サービスからの動画ダウンロード、MP3抽出、コース素材保存を実機能として説明するが、READMEはこの版をインターフェース変更とし、ブラウザ試験はサンプルデータのみ、デスクトップビルドは未試験と明記。 READMEによると、この版はインターフェース変更で、ブラウザではサンプルデータを使って試験済み、デスクトップビルドは未試験、インストーラーは未提供。投稿にある各サービスからの実ダウンロード、音声抽出、コース素材の保存、アカウント不要という条件はREADMEで確認できず、機能として確認済みとは扱わない。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/RealMarvelX/status/2138154630206931095"]
fetched_at: "2026-12-31T07:04:51.927211+00:00"
---

# LibreFileNow

## 出来ること

- READMEは、リンクやテキスト、リスト、.torrentファイルをウィンドウにドロップできるインターフェースを説明し、動画・音声・画像・コース・torrentを対象として掲げています。また、ツール一覧は156件、テーマは14種、言語は12種と記載されています。ただし同じREADMEで、この版はインターフェース変更であり、ブラウザ試験はサンプルデータ使用と説明されています。投稿にある実ダウンロード機能は確認済みとして扱えません。

## 目的・背景

- LibreGetを基にした、インターフェースを再設計した版です。READMEは、更新を受け入れると元のインターフェースに戻ると説明しています。

## 依存関係

- READMEに記載された構成はTauri 2、Rust、Svelte 5、yt-dlp、FFmpegです。ブラウザデモにはNode 22とpnpm 10が必要とされています。

## 実行条件

- ブラウザデモはサンプルデータを使い、ダウンロードは行いません。デスクトップアプリのビルドにはRustとTauriの前提条件が必要です。READMEの記載時点でデスクトップビルドは未試験で、インストーラーはありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ブラウザでサンプル画面を試すには、README記載の手順でリポジトリをcloneし、`pnpm install`、`pnpm dev:demo`を実行します。デスクトップ開発・ビルドは前提条件を導入したうえで`pnpm tauri dev`または`pnpm tauri build`を実行する手順です。

## 変更履歴

- 2026-12-31: 初回登録
