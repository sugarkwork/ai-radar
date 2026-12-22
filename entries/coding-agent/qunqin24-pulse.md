---
name: "Pulse"
genre: "coding-agent"
url: "https://github.com/qunqin24/Pulse"
repo: "qunqin24/Pulse"
license: "Apache-2.0"
stars: 708
language: "Swift"
created: "2026-08-30"
updated: "2026-12-21"
forks: 80
open_issues: 2
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 32393
archived: false
flags: ["unverified"]
risk_notes: "投稿では監視対象を19サービスとしていますが、READMEは85サービスと記載しています。対象数は投稿とREADMEで一致しません。READMEには推定値が一部あるとの記載もありますが、投稿にある「消費速度から枯渇時刻を推算」の具体的な条件や精度は、この資料だけでは確認できません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ruyi3699/status/2122402320595951688"]
fetched_at: "2026-12-22T07:03:18.215471+00:00"
---

# Pulse

## 出来ること

- 公式READMEによると、PulseはmacOS上でAIコーディングサービスの利用状況を表示するアプリです。利用状況リング、各制限とリセット時刻の表示、消費ペースに基づく枯渇時刻の予測、メニューバー表示などをREADMEが機能として挙げています。READMEは85サービスに対応すると記載しています。

## 目的・背景

- READMEは、利用状況を確認するために各サービスの利用ページを開かずに済むmacOSモニターとして説明しています。PulseアカウントやPulseサーバーは不要で、利用者がすでに使っているログイン情報を用いるとREADMEに記載されています。

## 依存関係

- READMEによると、アプリはSwift／SwiftUI製です。利用状況の取得経路はサービスごとに異なり、サービス独自の利用状況エンドポイント、エディターのログイン、ローカルの言語サーバー、または利用者が入力するキーなどを使うと説明されています。

## 実行条件

- README記載の実行環境はmacOS 14 Sonoma以降で、Apple SiliconとIntelに対応します。ソースからビルドするには、Command Line ToolsだけでなくmacOS 26 SDKを含むフル版Xcodeが必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. GitHub Releasesから最新のPulse-x.y.z.dmgをダウンロードします。
2. ディスクイメージを開き、PulseをApplicationsフォルダへドラッグします。
3. 初回起動時に監視するサービスを選び、Doneを押します。初期状態ではサービスは未選択で、Doneを押すまで認証情報の読み取りと利用状況の確認は始まらないとREADMEに記載されています。
4. メニューバーからPulseを利用します。

## 変更履歴

- 2026-12-22: 初回登録
