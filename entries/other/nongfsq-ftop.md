---
name: "ftop"
genre: "other"
url: "https://github.com/Nongfsq/ftop"
repo: "Nongfsq/ftop"
stars: 472
forks: 30
open_issues: 0
size_kb: 27615
language: "Swift"
created: "2026-10-06"
updated: "2026-12-30"
archived: false
license: "MIT"
commits_30d: 10
commits_90d: 82
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/Chenfacai0/status/2125984927791317029"]
fetched_at: "2026-12-31T08:35:49.041616+00:00"
---

# ftop

## 出来ること

- Apple Silicon MacのCPUコア使用率と周波数、メモリ使用量・圧縮・スワップ・メモリ圧力、ネットワーク速度、GPU使用率・周波数・メモリ・消費電力、温度、消費電力、プロセスをフローティングパネルに表示する。サイズ変更に応じて表示レイアウトが変わり、メニューバーにも最大3項目を表示できる。

## 目的・背景

- ローカルモデルの実行や長時間のビルドなど、コンピューターが処理中にCPU、メモリ、ネットワークの状態と負荷の高いアプリをデスクトップ上で確認するためのネイティブモニター。READMEでは現在値のみを表示し、履歴グラフやディスク表示はないとしている。

## 依存関係

- ソースからビルドする場合はXcodeが必要。READMEにはXcode 27でビルド・テストしたとある。

## 実行条件

- Apple Silicon搭載Mac、macOS 15以降。リリース配布はarm64向けDMGまたはZIP。Homebrew caskからの導入とソースからのビルド方法もREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Homebrewの場合は `brew install --cask ftop`。起動は `ftop`、表示の切り替えは `ftop toggle`、終了は `ftop quit`。

## 変更履歴

- 2026-12-31: 初回登録
