---
name: "Captae"
genre: "other"
url: "https://github.com/sol1560/Captae"
repo: "sol1560/Captae"
license: "AGPL-3.0"
stars: 343
language: "Rust"
created: "2026-11-26"
updated: "2026-11-28"
forks: 36
open_issues: 1
commits_30d: 11
commit_cadence: "weekly"
commits_90d: 11
size_kb: 13237
archived: false
flags: []
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
risk_notes: ""
sources: ["https://x.com/solllin/status/2126583398101897672"]
fetched_at: "2026-11-28T14:30:47.863163+00:00"
---

# Captae

## 出来ること

- 動画・音声のダウンロードとローカル素材管理、字幕検索、形式変換、精密な切り抜き、字幕生成などに対応するとREADMEに記載。動画の音声をローカルで文字起こしし、文字稿とキーフレームをAI対話に渡す機能や、MCPサーバー経由でAIアシスタントからダウンロード・変換・字幕・素材検索などを操作する機能も説明されている。

## 目的・背景

- ダウンロードしたメディアを検索可能な素材ライブラリにまとめ、デスクトップアプリやブラウザー拡張、MCP対応AIアシスタントから利用するためのツール。READMEでは、ファイル、素材、ログイン状態は利用者のコンピューター内に置くと説明している。

## 依存関係

- ウェブ動画の取得には同梱のyt-dlpを使用するとREADMEに記載。開発にはRustとNodeが必要。エンドツーエンドテストにはffmpeg、aria2c、yt-dlpが必要とされている。

## 実行条件

- macOS（Apple Silicon）、Windows 10/11（x64）、Linux（x86_64）向けの配布形式をREADMEに記載。LinuxのdebはUbuntu 22.04以降またはDebian 12、AppImageはglibc 2.35以上が条件。音声文字起こしの初回利用では約60 MBのコンポーネントと約480 MBの認識モデルをダウンロードする。

対応言語: 界面・提示・コマンドラインは簡体字中国語、英語、繁体字中国語、日本語、韓国語、ドイツ語、スペイン語、フランス語に対応。音声認識の入力言語、文字起こしの出力言語についてREADMEに対応言語の明示なし。（出典: https://github.com/sol1560/Captae）
日本語対応: 界面・提示・コマンドラインは日本語に対応。音声認識の入力・出力における日本語対応はREADMEから確認できない。（出典: https://github.com/sol1560/Captae）

## 最短手順

- GitHub Releasesから利用OS向けの配布物を取得してインストールする。AIアシスタント連携はアプリの「AI助手」ページから設定する。Claude DesktopとCursorでは表示された設定変更を確認して書き込み、Claude Codeではページに表示される `claude mcp add` コマンドを実行する。

## 変更履歴

- 2026-12-04: 初回登録
