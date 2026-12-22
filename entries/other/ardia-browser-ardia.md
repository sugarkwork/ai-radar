---
name: "Ardia"
genre: "other"
url: "https://github.com/ardia-browser/ardia"
repo: "ardia-browser/ardia"
flags: ["unverified"]
risk_notes: "投稿の「Arc + Dia 合体」という説明はREADMEで確認できず、設計上の由来は不明。"
stars: 5625
forks: 694
open_issues: 2836
size_kb: 1569249
language: "Rust"
created: "2026-06-19"
updated: "2026-12-22"
archived: false
license: "GPL-3.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/GitTrend0x/status/2134083915736363058"]
fetched_at: "2026-12-22T23:28:33.396192+00:00"
---

# Ardia

## 出来ること

- 公式READMEは、折りたたみ式サイドバー、分割表示、uBlock Originを内蔵したChromiumブラウザと説明しています。デスクトップではタブの固定、プロフィールの分離、最大3ペインの表示、ピクチャー・イン・ピクチャー、Chrome Web Storeの拡張機能インストールを案内しています。

## 目的・背景

- READMEには「Room to browse.」とあり、Arcからの移行案内へのリンクがあります。投稿者は「Arc + Dia 合体」と紹介していますが、その由来や具体的な統合内容はREADMEから確認できません。

## 依存関係

- macOSでローカルビルドする場合、READMEは固定版Rustツールチェーン、Node 24、pnpm 12を挙げています。macOS向けビルドにはXcode 26以降も必要です。

## 実行条件

- READMEに記載された配布先は、macOS 14以降、Windows x64/Arm64、Linux x86-64/Arm64、iPhone（TestFlight）、Android（APK）です。macOS 14以降にはApple Silicon向けDMGとIntel向けダウンロード案内があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- macOSでビルドする場合は、リポジトリのルートで `pnpm install` を実行し、続けて `scripts/build-gpui-macos.sh --out build` を実行します。READMEの起動例は、`build/Ardia.app` を新しい一時プロフィールでバックグラウンド起動します。

## 変更履歴

- 2026-12-22: 初回登録
