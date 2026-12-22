---
name: "Yab"
genre: "other"
url: "https://github.com/yetanotherbrowser/yab"
repo: "yetanotherbrowser/yab"
license: "Apache-2.0"
stars: 1014
language: "Swift"
created: "2026-11-14"
updated: "2026-12-21"
forks: 143
open_issues: 1087
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 76402
archived: false
flags: ["unverified"]
risk_notes: "投稿の「MacとiPhoneで同期」は、READMEではMacとiPhone間の任意のエンドツーエンド暗号化同期と説明されています。投稿にあるAIエージェントの送信・支払い・削除前の確認はREADMEでも確認できますが、実用性や動作は独立検証していません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Ryrenz/status/2122602152157745545"]
fetched_at: "2026-12-22T17:07:18.363215+00:00"
---

# Yab

## 出来ること

- 公式READMEによると、YabはMac向けブラウザーで、iPhoneアプリもあります。WebKitを使い、Apple silicon搭載Macではタブ単位またはサイト単位でChromiumも使えます。READMEはChromiumでChrome拡張、DevTools、Chrome Web Storeを利用できるとしています。広告ブロッカーはリクエスト前に動作し、`⇧⌘H`でサイト上の要素を非表示にできます。前回のセッションのタブはクリックするまで読み込まれません。AIエージェントは専用タブで動き、プライベートタブを見られず、送信・支払い・削除の前に確認を求めると説明されています。同期は任意で、MacとiPhone間のエンドツーエンド暗号化方式です。

## 目的・背景

- READMEはYabを「Mac向けの小さく静かなブラウザー」と説明しています。投稿者は、Safariの軽快さとChrome拡張の利用を両立する選択肢として紹介しています。

## 依存関係

- READMEのビルド手順ではMacとXcode 26以降が必要です。

## 実行条件

- READMEには、配布アプリの案内としてmacOS 15.4以降とあります。ビルドした開発版は独自のbundle id、設定、データ、キーチェーン項目を持ち、通常版と並行して動かせると説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式README記載の開発版ビルド手順：
```bash
git clone https://github.com/yetanotherbrowser/yab.git
cd yab && ./build.sh
open "build/yab Dev.app"
```
MacとXcode 26以降が必要です。READMEによると、開発版はad hoc署名で、Apple Developerアカウントは不要です。

## 変更履歴

- 2026-12-22: 初回登録
