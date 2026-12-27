---
name: "HermesTube"
genre: "agent-framework"
url: "https://github.com/pedroberaldo87/Hermes-Tube"
repo: "pedroberaldo87/Hermes-Tube"
flags: ["unverified"]
risk_notes: "READMEではCleanup、Telegram、routines、チャットの動画カード、youtube.comバーの一部について、実アカウント1件でエンドツーエンド実行したと説明されています。広い環境での再現性は確認できていません。また、公式YouTube APIを使わず、YouTube利用規約に抵触する可能性があるとREADMEが注意しています。"
stars: 14
forks: 0
open_issues: 1
size_kb: 17546
language: "TypeScript"
created: "2026-11-11"
updated: "2026-11-26"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 8
commit_cadence: "monthly"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2125076982295650787"]
fetched_at: "2026-12-27T21:30:41.178294+00:00"
---

# HermesTube

## 出来ること

- Hermes Desktopに登録チャンネルのページを追加し、フォルダー・タブ・プレイリストの管理、動画の閲覧、トピック別タブの作成、整理候補の提案などを行う。Chrome拡張でブラウザーにもフォルダーを表示でき、Hermesのツール、`/tube`コマンド、任意のroutinesを提供するとREADMEに記載。

## 目的・背景

- YouTubeの登録チャンネルをHermes内に持ち込み、表示する内容を利用者が管理できるようにする。READMEはデータがローカルに保存され、HermesTube独自のクラウド、アカウント、APIキー、テレメトリーを使わないと説明している。

## 依存関係

- Hermes Agent 0.23.1以上、Chrome 120以上のManifest V3拡張がREADMEに記載されている。

## 実行条件

- Hermesにモデルを設定済みの場合に特に役立つとREADMEに記載。Chrome拡張は利用者が読み込む形式で、Chrome Web Storeからの配布ではない。YouTubeアカウントには読み込んだ拡張経由でのみアクセスすると説明されている。

対応言語: READMEは英語とブラジルポルトガル語で動作すると記載。機能ごとの言語条件は不明。（出典: https://github.com/pedroberaldo87/Hermes-Tube）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのInstallation手順に従い、Hermes Agent 0.23.1以上の環境へプラグインを導入し、必要に応じて同梱のChrome拡張をChrome 120以上へ読み込む。具体的な導入コマンドはこの入力に含まれたREADME本文の範囲では確認できない。

## 変更履歴

- 2026-12-27: 初回登録
