---
name: "Capptivo"
genre: "other"
url: "https://github.com/SECHAK-AG/capptivo"
repo: "SECHAK-AG/capptivo"
license: "MIT"
stars: 1205
language: "TypeScript"
created: "2026-07-28"
updated: "2026-10-13"
forks: 117
open_issues: 43
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 28
size_kb: 469721
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/bkdgiffug/status/2121772168556036402"]
fetched_at: "2026-12-16T19:57:10.754198+00:00"
---

# Capptivo

## 出来ること

- macOS、Windows、Linux向けの画面録画ツール。ディスプレイ・ウィンドウ・範囲の録画、カメラ映像、マイク・システム音声の収録、注釈、カーソル追従やクリックに基づくズーム、字幕機能をREADMEで案内している。Linuxでは範囲選択に未対応で、編集時にクロップする。

## 目的・背景

- 作者はScreen StudioやCursorfulのオープンソース代替として紹介し、自身の必要に合わせて作ったツールだとREADMEに記載している。

## 依存関係

- 開発にはRust 1.98.0、.node-versionで指定されたNode、Corepackが必要。字幕にはシステム上のwhisper.cppのwhisper-cliが必要で、モデル重みは初回利用時にアプリがダウンロードする。

## 実行条件

- macOS 13.0以降、Windows 10 version 2004（build 19041）以降、またはPipeWire 1.0以降のLinux環境が対象。Windowsでは既定のハードウェアアダプターがDirect3D feature level 11_0以上であることが必要。

対応言語: READMEはUIの言語切替として英語、フランス語、スペイン語、イタリア語、ドイツ語、ポルトガル語、ロシア語、日本語、韓国語、中国語、アラビア語を列挙。録音内容や字幕の対応言語はこの記載だけでは確認できない。（出典: https://github.com/SECHAK-AG/capptivo）
日本語対応: UIの言語切替に日本語が含まれる。録音内容や字幕生成での日本語対応はREADMEの該当記載からは確認できない。（出典: https://github.com/SECHAK-AG/capptivo）

## 最短手順

- 開発起動は `corepack pnpm install` の後に `corepack pnpm tauri dev` を実行する。Windowsでリポジトリ内のポータブルRustを使う場合は、README記載の `powershell -ExecutionPolicy Bypass -File scripts/with-local-rust.ps1 corepack pnpm tauri dev` を実行する。

## 変更履歴

- 2026-12-16: 初回登録
