---
name: "OrganUI Ear"
genre: "3d-motion"
url: "https://github.com/organui/ear-3d"
repo: "organui/ear-3d"
license: "MIT"
stars: 1
language: "TypeScript"
created: "2026-10-16"
updated: "2026-10-16"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 1003
archived: false
flags: ["unverified"]
risk_notes: "投稿文にある220 Hzから880 Hzへの音の変化、実際の音声に基づく波形・周波数スペクトル、および音から神経信号への変換を示すアニメーションは、READMEでは確認できません。リポジトリがその投稿動画の機能を実装するかは未確認です。READMEによれば、公開デプロイと専門家による解剖学レビューは未完了です。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/thegreatest_sv/status/2135802220662939850"]
fetched_at: "2026-12-24T12:26:58.299342+00:00"
---

# OrganUI Ear

## 出来ること

- READMEによると、耳の外耳・中耳・内耳の16構造を選択できる3Dエクスプローラーです。モデルの回転・拡大縮小、前方・側方・上方の視点切り替え、構造の選択・分離・非表示、5か所のガイドツアーに対応します。選択した構造を強調し、ほかを薄く表示します。

## 目的・背景

- 耳の解剖構造を閲覧・操作する教育用インターフェースのデモです。READMEには、診断・臨床用途ではなく、専門家による解剖学レビューは未完了とあります。

## 依存関係

- README記載の構成はReact、TypeScript、Three.js、React Three Fiber、Vite、Bunです。モデルはリポジトリ内のGLBを使い、依存関係のインストール後にモデルのダウンロード、APIキー、アカウント、環境変数は不要と記載されています。

## 実行条件

- Bun 1.4.2以上をインストールし、リポジトリをcloneして `bun install --frozen-lockfile`、`bun run dev` を実行します。READMEにはローカルデモとして記載され、公開デプロイは未実施です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、`git clone https://github.com/organui/ear-3d.git`、`cd ear-3d`、`bun install --frozen-lockfile`、`bun run dev` の順です。起動後、ブラウザーで開いてモデルをドラッグして回転し、Anatomyから構造を選択します。

## 変更履歴

- 2026-12-24: 初回登録
