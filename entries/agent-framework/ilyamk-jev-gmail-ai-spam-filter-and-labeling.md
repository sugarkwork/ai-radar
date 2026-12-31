---
name: "jevMail"
genre: "agent-framework"
url: "https://github.com/ilyamk/jev-gmail-ai-spam-filter-and-labeling"
repo: "ilyamk/jev-gmail-ai-spam-filter-and-labeling"
license: "MIT"
stars: 28
language: "JavaScript"
created: "2026-09-19"
updated: "2026-11-11"
forks: 7
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 16100
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能・価格・データ取り扱いに関する説明は作者の記述です。独立した実機検証は行っていません。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/GitTrend0x/status/2138266638034018400"]
fetched_at: "2026-12-31T12:28:49.711555+00:00"
---

# jevMail

## 出来ること

- Google Apps Scriptプロジェクトとして自分のGoogleアカウント内で動かし、Gmailのメッセージを設定した最大12個のラベルへ分類します。最初にヘッダーとGmail snippetをJevへ送り、信頼度がしきい値未満の場合やアーカイブに強い根拠が必要な場合は本文テキストを取得して再分類します。プレビュー、ラベル付け、条件付きアーカイブ、実行予算、処理状況・費用表示に対応するとREADMEは説明しています。

## 目的・背景

- 送信者やキーワードだけのフィルターでは扱いにくいメールの意図や文脈を、利用者が自然言語で定義した分類基準で整理することを目的としています。READMEは、信頼度を判断材料として使い、プレビューから始めて基準としきい値を調整するよう案内しています。

## 依存関係

- READMEに明記された構成はGoogle Apps Script、Gmail、TypeSafe Jev、およびOpenRouterです。

## 実行条件

- 自分のGoogleアカウントにGoogle Apps Scriptプロジェクトとして配置して利用します。READMEはJevの利用にOpenRouterを示しています。APIキーの設定手順、必要な権限の詳細、対応環境の網羅的な条件は、提供されたREADME本文から確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Google Apps Scriptプロジェクトを自分のGoogleアカウントに配置します。2. 処理対象をInboxまたはAll Mailから選び、必要なら未読のみ・サンプル件数を設定します。3. 分類ラベルと自然言語の基準、信頼度しきい値、実行予算を設定します。4. まずプレビューで結果を確認し、必要に応じて基準を調整します。5. ラベル適用を実行し、必要な場合に限り、アーカイブ対象ラベルとしきい値を設定します。READMEによると、アーカイブはINBOXラベルを外す処理で、削除やSpam/Trashへの移動ではありません。

## 変更履歴

- 2026-12-31: 初回登録
