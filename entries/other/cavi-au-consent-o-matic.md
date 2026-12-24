---
name: "Consent-O-Matic"
genre: "other"
url: "https://github.com/cavi-au/Consent-O-Matic"
repo: "cavi-au/Consent-O-Matic"
license: "unknown"
stars: 4376
language: "JavaScript"
created: "2019-11-28"
updated: "2026-02-07"
forks: 230
open_issues: 179
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 2300
archived: false
flags: ["unverified"]
risk_notes: "投稿の「Chrome、Firefox、Edge、モバイルSafari対応」はREADME冒頭の配布リンクで確認できるが、対象プラットフォームごとの実行条件や機能差はREADME本文だけでは確定できない。ライセンスは添付READMEに記載がなく、取得済みメタデータでもunknown。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/ruyi3699/status/2135780221173264728"]
fetched_at: "2026-12-24T02:14:53.180818+00:00"
---

# Consent-O-Matic

## 出来ること

- 公式READMEによると、Consent-O-Maticはウェブサイトの同意バナーを自動処理するブラウザー拡張機能。利用者が設定した希望を一般的なCMPバナーに適用し、処理後は拡張機能アイコン横のチェックマークで確認できる。READMEは200以上のCMPに対応すると記載している。

## 目的・背景

- READMEは、Cookie同意バナーで同じ選択を繰り返す手間を減らすことを目的として説明している。自動処理の対象は認識できるバナーであり、すべてのサイトや表示で動作することを示すものではない。

## 依存関係

- ソースからビルドする場合、READMEにある手順は公式リポジトリをcloneし、npm installを実行してから、Firefox・Chromium・Safari向けのいずれかのビルドスクリプトを実行する。READMEはSafariではさらにXCodeプロジェクトを読み込んでアプリをビルドすると説明している。

## 実行条件

- READMEはChrome/Chromium系とFirefox向けに、展開済みリリースまたはビルド成果物をブラウザーの開発者機能から読み込む手順を説明している。Safari向けはXCodeプロジェクトで追加ビルドが必要。ブラウザーバージョンなどの詳細条件は添付READMEの範囲では不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式ストアから拡張機能をインストールし、初期設定で希望を設定する。READMEは、認識対象のCMPバナーに設定を適用し、拡張機能アイコン横のチェックマークで処理を確認できると説明する。公式ストア経由のインストールをREADMEは推奨している。

## 変更履歴

- 2026-12-24: 初回登録
