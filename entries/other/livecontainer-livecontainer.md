---
name: "LiveContainer"
genre: "other"
url: "https://github.com/LiveContainer/LiveContainer"
repo: "LiveContainer/LiveContainer"
stars: 16173
forks: 1554
open_issues: 53
size_kb: 14926
language: "Swift"
created: "2023-07-14"
updated: "2026-12-27"
archived: false
license: "AGPL-3.0"
commits_30d: 16
commits_90d: 33
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/Chenfacai0/status/2137940958717399387"]
fetched_at: "2026-12-29T16:27:50.244412+00:00"
---

# LiveContainer

## 出来ること

- iOSアプリをLiveContainer内で起動するランチャー。READMEによると、無料開発者アカウントのアプリ数・App ID数の制限をコンテナ内のアプリには適用せず、同じアプリの複数バージョンと複数のデータコンテナを利用できる。ただし、すべてのアプリが動作するわけではない。

## 目的・背景

- READMEではエミュレーターやハイパーバイザーではなく、ゲストアプリの実行ファイルを変更して読み込む方式と説明している。iOS 26未満でJITが利用可能な場合はコード署名をバイパスし、それ以外の場合はLiveContainerと同じ証明書でアプリを署名すると記載されている。

## 依存関係

- READMEの要件はAltStore 2.0以降またはSideStore 0.6.0以降。マルチタスク対象アプリでJITを有効にするには、PID指定のアタッチに対応するJIT有効化ツールが必要とされる。

## 実行条件

- iOSまたはiPadOS 15以降。マルチタスクにはiOSまたはiPadOS 16以降が必要。READMEは、サードパーティ製の非公開ビルドにはコンテナ内のデータや認証情報へのアクセス権があると注意している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEからインストールガイドを参照してLiveContainerを導入する。LiveContainerを開き、右上のプラスアイコンからIPAファイルを選択し、次回起動するアプリを選ぶ。アプリを長押しすると管理できる。

## 変更履歴

- 2026-12-29: 初回登録
