---
name: "Clipy"
genre: "other"
url: "https://github.com/Clipy/Clipy"
repo: "Clipy/Clipy"
license: "unknown"
stars: 9053
language: "Swift"
created: "2015-06-20"
updated: "2026-12-27"
forks: 850
open_issues: 84
commits_30d: 46
commit_cadence: "daily"
commits_90d: 94
size_kb: 117437
archived: false
flags: ["unverified"]
risk_notes: "投稿記載の2.0.0の検索機能、画像内文字認識、入力方式切替、日本語・中国語の組字対応、その他の追加機能やGitHub Actionsのビルド検証については、提供されたREADMEで確認できていません。READMEはローカルビルドでAd-Hoc署名へ切り替える手順を説明しています。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/KOF97AI/status/2137432296907293164"]
fetched_at: "2026-12-28T16:18:14.276780+00:00"
---

# Clipy

## 出来ること

- READMEによると、ClipyはmacOS向けのクリップボード拡張アプリです。クリップボード履歴やスニペットへ既定のキーボードショートカットからアクセスできます。

## 目的・背景

- READMEでは、クリップボード履歴、スニペット、設定をメニューから利用できるアプリとして説明されています。

## 依存関係

- 提供されたREADMEに記載された開発環境はmacOS 26.6 Tahoe以降とXcode 27.3です。Firebase機能を使う場合は独自のGoogleService-Info.plistが必要ですが、Firebaseを使わないローカルビルドには不要とされています。

## 実行条件

- README記載の要件はmacOS 14 Sonoma以降です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ローカルビルドはXcodeでClipy.xcodeprojを開き、Configurations/CodeSigning.xcconfigでConfigurations/CodeSigning-AdHoc.xcconfigのinclude行を有効にしてから、Clipyスキームをビルドします。READMEは、安定した署名証明書なしでビルドするとアクセシビリティ権限を再度求められる場合があるため、Ad-Hoc署名への切替を案内しています。

## 変更履歴

- 2026-12-28: 初回登録
