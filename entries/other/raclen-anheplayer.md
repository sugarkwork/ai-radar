---
name: "AnhePlayer"
genre: "other"
url: "https://github.com/raclen/AnhePlayer"
flags: ["unverified"]
risk_notes: "このリポジトリはアーカイブ済みで、デスクトップ版の開発・最新版配布は新しい主リポジトリへ移行したとREADMEに記載。投稿文が述べる音源検査サイトの4時間ごとの自動検査や対応プラットフォーム一覧は、このREADMEでは確認できない。"
repo: "raclen/AnhePlayer"
stars: 145
forks: 9
open_issues: 1
size_kb: 29036
language: "TypeScript"
created: "2026-03-22"
updated: "2026-12-12"
archived: true
license: "AGPL-3.0"
commits_30d: 66
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/fhwofjow51260/status/2130647226602975685"]
fetched_at: "2026-12-28T12:45:46.927143+00:00"
---

# AnhePlayer

## 出来ること

- READMEによると、AnhePlayerはWindows向けデスクトップ音楽プレーヤーで、ローカル曲の再生・管理、洛雪歌单の取り込み、洛雪音源プラグインの切り替え、歌詞表示、ダウンロード、オンラインラジオなどに対応する。音源を有効にすると、検索ページでその音源が対応する音楽プラットフォームを検索できる。

## 目的・背景

- ローカル音楽の再生と曲庫管理に加え、洛雪音源を利用したオンライン検索・再生を同じアプリで扱う。READMEは、オンライン曲の再生音源をアプリに内蔵していないこと、検索結果があっても再生URLや音質が利用可能とは限らないことを説明している。

## 依存関係

- 開発・ビルド環境としてNode.js 22、pnpm 9以上、Rust stableを記載。WindowsではVisual Studio C++ Build ToolsとWebView2 Runtimeも必要とされる。

## 実行条件

- READMEに記載された現行デスクトップ版の配布対象はWindows 10/11（x64）で、インストーラー形式は.exeまたは.msi。旧リポジトリは歴史的な版の記録用として保持され、デスクトップ版の主リポジトリはraclen/AnhePlayer-Desktopへ移行したとされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 洛雪音源を使うには、アプリの「プラグイン管理 → インストール插件」からローカルの洛雪.jsスクリプトを選ぶか、.jsを指すHTTP(S) URLを貼り付ける。複数の音源パックを保持でき、使う音源のカードを有効にすると他の音源は無効になる。再生できない場合はプラグイン管理ページの「検測」でプラットフォーム別の結果を確認し、平台タグにカーソルを合わせて失敗理由を見る。

## 変更履歴

- 2026-12-28: 初回登録
