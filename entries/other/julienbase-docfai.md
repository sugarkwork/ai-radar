---
name: "Docfai"
genre: "other"
url: "https://github.com/Julienbase/Docfai"
repo: "Julienbase/Docfai"
license: "MIT"
stars: 7
language: "TypeScript"
created: "2026-10-23"
updated: "2026-12-14"
forks: 0
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 6
size_kb: 8895
archived: false
flags: ["unverified"]
risk_notes: "投稿にある「Claudeが自動で文字起こしと図解を完成させる」という説明はREADMEで確認できない。README記載の機能は画面録画・クリック時のキャプチャ、動画のシーン変化検出による手順抽出、注釈やフローチャートの編集、各形式へのエクスポート。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/Karloeb0/status/2137586880313262263"]
fetched_at: "2026-12-28T18:20:21.759408+00:00"
---

# Docfai

## 出来ること

- 画面を録画して手順ガイドを作成できる。ホットキーでのキャプチャやクリックごとの自動キャプチャに対応し、既存動画からシーン変化を検出して手順を抽出できる。手順への注釈・ハイライト・ぼかし・フローチャート追加、PDF、DOCX、PPTX、HTML、Markdown、動画へのエクスポートをREADMEが説明している。

## 目的・背景

- 画面録画をステップ形式のガイドに変換するWindowsデスクトップアプリとして公開されている。READMEによると処理はローカルで行われ、アカウント、テレメトリー、クラウドサービスは不要。

## 依存関係

- ソースからビルドする場合、Node.js 22以降、Visual Studio Build Toolsの「Desktop development with C++」ワークロードが必要。初回ビルドにはElectron、NSIS、FFmpegの取得のためインターネット接続が必要。クリックキャプチャ用ネイティブモジュールをnode-gypでコンパイルする。

## 実行条件

- Windows 10または11（64-bit）。配布版はGitHub Releasesからインストーラーを取得して実行する。インストーラーはコード署名されていないため、Windows SmartScreenの警告が表示される場合がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 配布版はGitHub Releasesの最新リリースから `Docfai-Setup-<version>.exe` を取得して実行する。ソースから開発実行する場合はWindows上で `npm install`、続けて `npm run electron-dev`。

## 変更履歴

- 2026-12-28: 初回登録
