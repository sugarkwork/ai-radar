---
name: "WeChatBridge（微信流）"
genre: "other"
url: "https://github.com/freestylefly/WeChatBridge"
repo: "freestylefly/WeChatBridge"
license: "MIT"
stars: 2824
language: "Kotlin"
created: "2026-09-21"
updated: "2026-12-08"
forks: 624
open_issues: 26
commits_30d: 32
commit_cadence: "daily"
commits_90d: 100
size_kb: 44802
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿はmacOS 14以上を必要条件としている一方、公式READMEは構築にXcode 16（Xcode 16自体はmacOS 14.5以上）を挙げつつ、構築したアプリはmacOS 13以上で実行可能としています。 対象OSの記述に食い違いがあります。投稿文はmacOS 14以上としていますが、公式READMEはmacOS 13以上で実行可能と記載しています。WeChat 4.1.13以上が必要との記述はREADMEにもあります。"
type: "repo"
added: "2026-12-13"
first_seen: "2026-12-13"
sources: ["https://x.com/ruyi3699/status/2121443503217451065"]
fetched_at: "2026-12-13T11:17:51.451124+00:00"
---

# WeChatBridge（微信流）

## 出来ること

- 公式READMEによると、WeChatで合併転送したチャット記録をCodex、ClaudeなどのAIアプリへ送り、チャット記録を貼り付けるほか、Obsidianや指定フォルダーへMarkdownと元の添付ファイルを保存できます。クリップボードへのコピーや任意アプリへの送信にも対応すると説明されています。これらはREADMEに記載された機能説明です。

## 目的・背景

- READMEは、macOS版WeChatの「転发到其他应用」メニューにAIアプリなどが表示されない問題を補うため、WeChatから各アプリへ転送する入口を提供すると説明しています。

## 依存関係

- README記載の基本的な転送手順にはWeChatの合併転送機能とWeChatBridgeのインストールが必要です。macOSではWeChat 4.1.13以上が必要とされています。AIアプリ連携では対象アプリの利用が前提です。

## 実行条件

- 公式READMEはmacOS 13以上で実行可能と記載しています。投稿文のmacOS 14以上という条件とは食い違います。READMEにはWindows、Android、iOSの配布案内もありますが、各版の機能や条件は版ごとに確認が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの手順：1. 配布元からインストールし、macOSでは「微信流」をアプリケーションフォルダーへ移動する。2. 「微信流 → 設定 → 入口」で使う送信先を有効にする。3. WeChatでチャット記録を複数選択し、「合并转发」→「转发到其他应用」から微信流の入口を選ぶ。

## 変更履歴

- 2026-12-13: 初回登録
