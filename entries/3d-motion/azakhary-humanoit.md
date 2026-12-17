---
name: "Humanoit"
genre: "3d-motion"
url: "https://github.com/azakhary/humanoit"
repo: "azakhary/humanoit"
license: "MIT"
language: "JavaScript"
stars: 958
forks: 138
open_issues: 8
size_kb: 14100
created: "2026-12-15"
updated: "2026-12-16"
archived: false
commits_30d: 35
commits_90d: 35
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-17"
first_seen: "2026-12-17"
sources: ["https://x.com/azakhary/status/2133222828396724334"]
fetched_at: "2026-12-17T06:19:34.116091+00:00"
---

# Humanoit

## 出来ること

- 公式READMEは、ブラウザー上の3Dエディターでキャラクターの体や顔の調整、髪の編集、衣服のパターン編集と布のシミュレーション、アニメーション、モデルの書き出しができると説明しています。投稿者は音声に合わせた顔のアニメーション、動的な筋肉表現、MCP対応なども紹介していますが、これらの詳細はここで提供されたREADMEの記載からは確認できません。

## 目的・背景

- 公式READMEによると、身体・顔の編集、髪のグルーミング、パターンベースの衣服作成を一つのオープンソース3Dエディターにまとめるプロジェクトです。

## 依存関係

- ローカル実行にはHumanoit Companionが必要です。READMEは、Companionがキャラクターファイルを準備し、布シミュレーションなどの任意ツールも実行すると説明しています。

## 実行条件

- 公式README記載の条件は、デスクトップ版ChromeまたはEdge、Node.js 22.12以降です。初回セットアップではエディターファイル最大約440 MBに加え、インストーラーと不足ツールのダウンロードが発生すると記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリのルートで `npm ci`、続けて `npm run dev` を実行し、`localhost:5848/editor` を開きます。Humanoit Companionを起動し、エディターの接続承認画面で接続先を確認して許可し、表示されたパッケージと規約を確認してダウンロードします。続いてプロジェクトの保存先を選びます。README掲載の手順であり、実用性・再現性は独立に確認していません。

## 変更履歴

- 2026-12-17: 初回登録
