---
name: "Obscura"
genre: "coding-agent"
url: "https://github.com/h4ckf0r0day/obscura"
repo: "h4ckf0r0day/obscura"
license: "Apache-2.0"
stars: 38464
language: "Rust"
created: "2026-04-13"
updated: "2026-11-30"
forks: 3091
open_issues: 317
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 30778
archived: false
flags: ["unverified"]
risk_notes: "ブラウザー機能の対応範囲はビルドにより異なるとREADMEに記載。WebGLはLinux x86-64向けプレビューのみで、bubblewrapと非特権ユーザー名前空間が必要。実機での動作は未検証。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/mingzi206/status/2120365585171374448"]
fetched_at: "2026-12-01T09:44:24.401900+00:00"
---

# Obscura

## 出来ること

- READMEによると、ObscuraはウェブスクレイピングとAIエージェント自動化向けのRust製ヘッドレスブラウザーエンジンです。V8でJavaScriptを実行し、Chrome DevTools Protocolエンドポイントを介してPuppeteerやPlaywrightから接続できます。スクリーンショット、ライブページの画面配信、PDF出力にも対応すると説明されています。機能の対応範囲はビルドによって異なります。

## 目的・背景

- Chromiumのブラウザープロセスを使わずにページを描画することを掲げ、AIエージェントやスクレイピング用のブラウザー基盤を提供します。READMEではCloudflare Kitesurfの初期プロトタイプがObscuraをWorkersへ移植して作られたと紹介しています。

## 依存関係

- 標準配布アーカイブはChromeとNode.jsのインストール不要とREADMEに記載されています。ソースからビルドする場合はRustのCargoコマンドを使います。Linux x86-64向けWebGL 1プレビューにはbubblewrapと非特権ユーザー名前空間が必要です。

## 実行条件

- README記載の配布対象はLinux x86-64／ARM64、macOS Apple Silicon／Intel、Windows x86-64です。Windowsは32-bitビルドがなく、手動ZIP導入では同梱ランタイムDLLを実行ファイルと同じ場所に置く必要があります。Linuxリリースビルドの対象はUbuntu 22.04で、glibc 2.35以上の一般的なLTSサーバーで利用可能と説明されています。WebGLプレビューはLinux x86-64のみです。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのLinux x86-64向け例では、GitHub Releasesから`obscura-x86_64-linux.tar.gz`を取得・展開し、`./obscura fetch https://example.com --eval "document.title"`を実行します。Windowsではx86-64 ZIPを取得・展開してフォルダーをPATHに追加します。

## 変更履歴

- 2026-12-04: 初回登録
