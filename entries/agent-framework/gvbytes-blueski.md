---
name: "Blueski"
genre: "agent-framework"
url: "https://github.com/gvbytes/BlueSki"
repo: "gvbytes/BlueSki"
license: "MIT"
stars: 44
language: "Swift"
created: "2026-12-17"
updated: "2026-12-26"
forks: 5
open_issues: 0
commits_30d: 63
commit_cadence: "daily"
commits_90d: 63
size_kb: 12185
archived: false
flags: ["unverified"]
risk_notes: "作者の説明では、macOSで実アカウントを使って十分にテストしたのはCodexとAntigravity。Claude Code、Gemini、OpenAI、OpenRouter、ローカルサーバー等はmacOSで未テスト。WindowsではCodexとClaude Code等の実アカウントテストが記載されているが、README上に完成済みWindows配布物はない。記載された機能の独立した動作確認は未実施。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/KOF97AI/status/2136867762798756229"]
fetched_at: "2026-12-27T04:32:52.530939+00:00"
---

# Blueski

## 出来ること

- 音声またはテキストの指示でデスクトップ操作を行うmacOS・Windows向けアシスタント。READMEでは、アプリやタブを開く、スクロール、ウィンドウ整列、音量・再生操作などのローカルコマンドと、画面を読み取って操作する機能を説明している。操作モードは、カーソルやキー入力を使うDrive、ポインターを奪わず対象ウィンドウの操作要素を使うBackground、クリックせず案内を重ねるGuide、操作を実行せず計画を表示するDry-run。

## 目的・背景

- READMEでは、小型のネイティブデスクトップアシスタントとして説明されている。macOS版はAppKit/SwiftUI、ScreenCaptureKit、Apple Vision、Accessibility APIとRust製MCPサーバーを使用。Windows版は別アプリで、Rust、UI Automation、Windowsのテキスト認識、WebView2を使用する。

## 依存関係

- macOSのソースビルドにはmacOS 14以降、XcodeまたはSwift Command Line Tools、Rust（cargo）が必要。WindowsのビルドにはWindows 10（build 19041）以降、Rust、Python、Visual Studio Build Toolsの「Desktop development with C++」が必要。

## 実行条件

- macOSではREADMEにApple Siliconでのテストが記載され、実行時にアクセシビリティ、画面収録、マイク、音声認識の許可が必要とされている。WindowsはWindows 10 build 19041以降が要件。READMEによれば、macOSのV1.0.0は有料Apple Developer IDによるNotarizationが未実施。WindowsにはREADME記載時点で完成済みダウンロード版がなく、ソースからビルドする案内となっている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- macOSはリポジトリをcloneして `./scripts/build.sh` を実行し、生成されたアプリを開く。アプリに必要なmacOS権限を付与する。Windowsはリポジトリをcloneし、PowerShellで `./windows/build.ps1 -Install` を実行する。

## 変更履歴

- 2026-12-27: 初回登録
