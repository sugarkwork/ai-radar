---
name: "OS¹"
genre: "agent-framework"
url: "https://github.com/nickvasilescu/os1-her"
repo: "nickvasilescu/os1-her"
stars: 189
forks: 49
open_issues: 1
size_kb: 1201
language: "Python"
created: "2026-11-22"
updated: "2026-11-22"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 1
commit_cadence: "stale"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/GitTrend0x/status/2134136723554570685"]
fetched_at: "2026-12-22T14:09:43.278157+00:00"
---

# OS¹

## 出来ること

- 音声操作、Three.jsによる視覚表示、Hermesのバックグラウンド処理、Composio連携を統合する。作者は操作の取り消しキューや確認付き操作、2台のコンピューターへのアクセス制御を説明している。

## 目的・背景

- 映画『Her』に着想を得た音声優先の個人向けOS。作者によると、音声応答と時間のかかる作業を別の処理として構成する。

## 依存関係

- Node.js 22以上、uv、Python 3.12以上。フル構成ではAnthropic、LiveKit Cloud、Fish AudioのAPIキーが必要。TypeSafe/Jev、Composio、Orgoは任意。

## 実行条件

- Electron、React、Three.jsのデスクトップ構成。UIプレビューはAPIキー不要。フル構成にはHermes、オーケストレーター、音声ワーカーが必要。Fish Live 3の任意構成には公開HTTPSが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneしてディレクトリに移動し、git config core.hooksPath .githooks を設定する。.env.exampleを.envにコピーし、npm install を実行する。UIは OS1_PREVIEW=home npm run dev でプレビューできる。フル構成はREADMEのQuickstartに従いHermesプロファイルを導入し、Hermes、オーケストレーター、音声ワーカー、デスクトップを起動する。

## 変更履歴

- 2026-12-22: 初回登録
