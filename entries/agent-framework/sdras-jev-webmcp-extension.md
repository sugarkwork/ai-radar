---
name: "Jev × WebMCP Chrome Extension"
genre: "agent-framework"
url: "https://github.com/sdras/jev-webmcp-extension"
flags: ["unverified"]
risk_notes: "元投稿は精密な自動入力を強調しているが、README では状態変更に確認が必要で、配列引数は先頭要素のみ対応とされる。精度・速度の一般的な保証は確認できない。API の料金・無料枠は README に記載なし。"
repo: "sdras/jev-webmcp-extension"
stars: 140
forks: 9
open_issues: 1
size_kb: 493
language: "JavaScript"
created: "2026-09-19"
updated: "2026-09-20"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/GitTrend0x/status/2136092259921571958"]
fetched_at: "2026-12-25T01:00:41.007327+00:00"
---

# Jev × WebMCP Chrome Extension

## 出来ること

- Chrome のサイドパネルで、ページが公開する WebMCP ツールを検出し、入力文からツールと引数を予測する。信頼度と遅延を表示する。読み取り専用と明示された高信頼の呼び出しのみ自動実行できる。状態変更や重要な操作には確認が必要。配列引数は先頭要素のみ入力する。

## 目的・背景

- ページ固有の設定を用意せず、WebMCP のスキーマからツール選択と引数の質問を構成する。README によると Jev は型付きの回答と確率を返し、文章生成は行わない。ページ由来の定義は信頼できない入力として扱い、説明文の検査と実行確認を設けている。

## 依存関係

- WebMCP を公開するサイト、WebMCP が利用可能な Chrome、TypeSafe API キーが必要。開発用のテスト・ハーネス・評価には npm を使用し、実 API 評価では TYPESAFE_API_KEY を使う。拡張の導入にビルド工程はない。

## 実行条件

- Chrome 149 以降で WebMCP が利用可能なこと。README は origin trial または chrome://flags/#enable-webmcp-testing を案内している。アクセス権はサイトごとに付与する。API キーは検証後に chrome.storage.local に保存される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. chrome://extensions でデベロッパーモードを有効にし、Load unpacked でリポジトリのフォルダーを選ぶ。
2. 拡張のボタンでサイドパネルを開く。
3. 設定から TypeSafe の API キーを保存する。
4. WebMCP 対応サイトで Enable on (site) を押す。
5. 入力文を入力して予測を確認する。状態変更や重要な操作では確認操作に従う。

## 変更履歴

- 2026-12-25: 初回登録
