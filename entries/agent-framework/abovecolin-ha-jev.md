---
name: "Jev for Home Assistant"
genre: "agent-framework"
url: "https://github.com/AboveColin/HA-Jev"
repo: "AboveColin/HA-Jev"
license: "MIT"
stars: 93
language: "Python"
created: "2026-09-17"
updated: "2026-12-24"
forks: 14
open_issues: 1
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 19
size_kb: 3577
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/RealMarvelX/status/2124821696972570672"]
fetched_at: "2026-12-27T12:16:42.920828+00:00"
---

# Jev for Home Assistant

## 出来ること

- 質問を確率、選択肢と分布、または尺度上の数値としてセンサー化できます。5種類のアクションからオートメーション内で質問し、回答をレスポンス変数として利用できます。READMEでは、AI Task連携、カメラ画像を使う質問、Assist向け会話エージェント、状態確認用のRepairsカード、利用量レポート、25個のブループリントも案内されています。

## 目的・背景

- TypeSafe Jevに家について質問し、回答をHome Assistantのエンティティとしてオートメーションに利用するための連携です。READMEはJevを意思決定モデルと説明し、チャットモデルではないとしています。

## 依存関係

- Home Assistant 2026.9以降と、TypeSafeのAPIキーが必要です。READMEにはPython 3.14が開発・テスト時に必要とあり、テスト用の依存関係についても記載されています。

## 実行条件

- HACSからインストールするか、最新リリースの custom_components/jev をHome Assistantの config/custom_components/ にコピーして再起動します。設定画面でプロバイダーを選択し、APIキーを入力します。README記載のプロバイダーはJev (TypeSafe)、SubQ Snap、OpenRouter、ローカルサーバーです。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Home Assistant 2026.9以降でHACSから「Jev」を検索してインストールし、Home Assistantを再起動します。設定の「デバイスとサービス」から「Jev (TypeSafe)」を追加し、プロバイダーとAPIキーを設定した後、最初の質問を作成します。

## 変更履歴

- 2026-12-27: 初回登録
