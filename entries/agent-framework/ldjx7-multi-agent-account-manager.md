---
name: "叠号（Multi-Agent Account Manager）"
genre: "agent-framework"
url: "https://github.com/ldjx7/multi-agent-account-manager"
repo: "ldjx7/multi-agent-account-manager"
license: "Apache-2.0"
stars: 1689
language: "Rust"
created: "2026-11-18"
updated: "2026-12-22"
forks: 442
open_issues: 88
commits_30d: 52
commit_cadence: "daily"
commits_90d: 66
size_kb: 13235
archived: false
flags: ["unverified"]
risk_notes: "機能の実用性・再現性は未確認。READMEに記載された機能、対応プラットフォーム、利用条件は作者側の説明であり、独立検証済みではない。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/yiyirats/status/2135261050551545882"]
fetched_at: "2026-12-22T07:05:03.234791+00:00"
---

# 叠号（Multi-Agent Account Manager）

## 出来ること

- 公式READMEは、macOS・Windows・Android・iOS向けのAI複数アカウント作業台として、アカウントごとのログイン分離、複数AIの群聊、Markdownノート、代理設定、ローカルMCPサービスを説明している。作者によると、群聊には並行討論・レビュー・A2A引き継ぎ・指揮官による割り当てのモードがあり、高危操作には承認機能がある。これらはREADMEに記載された機能説明であり、独立した動作確認ではない。

## 目的・背景

- READMEでは、複数のAIアカウントを一つのアプリにまとめ、それぞれのログイン状態を分離しつつ、群聊や端末間同期で協業する用途として紹介されている。

## 依存関係

- 利用者向けの導入手順は対応プラットフォームごとの配布物を使うもの。READMEのローカル開発環境にはNode.js 22以上、Rust 1.85以上、Go 1.25以上が挙げられ、Android開発にはAndroid SDK/NDK 26以上、iOS開発にはmacOSとXcodeが必要とされている。

## 実行条件

- READMEによる配布物の条件は、macOS 14以上、Windows 10/11 x64（Windows 10の軽量版ではWebView2が必要）、Android 7.0以上、iOS 17.0以上。iOS配布物は未署名で、Sideloadly・SideStore・AltStoreのいずれかによる署名が必要とされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの「3 分钟快速开始」では、(1) GitHub Releasesから対応するインストーラーを入手して起動、(2) 左側でプラットフォームを選び、右上の「+ 新增」から最初のアカウントにログイン、(3) 必要に応じて代理池、端末間同期、群聊を設定する。Googleログインがブロックされた場合のCookieインポート手順も記載されている。

## 変更履歴

- 2026-12-22: 初回登録
