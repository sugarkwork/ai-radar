---
name: "Luciole"
genre: "other"
url: "https://github.com/noctalia-dev/luciole"
repo: "noctalia-dev/luciole"
license: "MIT"
stars: 2223
language: "C++"
created: "2026-10-29"
updated: "2026-12-27"
forks: 106
open_issues: 165
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 17660
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Ryrenz/status/2131776093136855100"]
fetched_at: "2026-12-27T08:32:31.763793+00:00"
---

# Luciole

## 出来ること

- Wayland向けのファイルマネージャー。グリッド・リスト・Miller列表示、タブ、複数ウィンドウ、分割表示、検索、画像・動画・テキスト・PDFページのプレビュー、コピーや移動などのファイル操作、アーカイブの閲覧・作成・展開、SFTP・SMB・WebDAVに対応するとREADMEに記載。ほかのアプリケーション向けにOpen/Saveダイアログを提供するポータルバックエンドも含む。

## 目的・背景

- READMEでは、大量のファイルがあるフォルダーでも滑らかな表示を目指し、フォルダー一覧・ファイル操作・サムネイル処理をバックグラウンドで行う設計や、サムネイルキャッシュの共有を説明している。性能に関する記述はプロジェクト作者による説明で、独立した実測結果は提示されていない。

## 依存関係

- C++23、Wayland、OpenGL ESを使用し、Qt・GTKは使用しないとREADMEに記載。

## 実行条件

- Waylandコンポジター上で動作するとREADMEに記載。Arch Linux、Fedora、Debian、Ubuntu向けパッケージ、ソースビルド、Nixの導入案内がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- インストールガイドに従って導入し、アプリケーションメニューまたは端末から `luciole` を起動する。特定のフォルダーを開く場合は `luciole ~/Downloads`。設定は Ctrl+, から開くか、`~/.config/luciole/config.toml` を編集する。

## 変更履歴

- 2026-12-27: 初回登録
