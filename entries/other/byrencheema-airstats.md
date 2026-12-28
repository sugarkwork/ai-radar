---
name: "AirStats"
genre: "other"
url: "https://github.com/byrencheema/airstats"
repo: "byrencheema/airstats"
license: "MIT"
stars: 544
language: "Swift"
created: "2026-08-02"
updated: "2026-12-22"
forks: 33
open_issues: 6
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 42
size_kb: 1980
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/bkdgiffug/status/2130952409535099097"]
fetched_at: "2026-12-28T02:57:26.576123+00:00"
---

# AirStats

## 出来ること

- CPU、メモリ、GPU、ネットワーク、ディスク、バッテリー、温度、プロセス、ホストの統計をカーネルから取得し、メニューバー、クリックで開くパネル、デスクトップウィジェットに表示する。

## 目的・背景

- READMEは、常時動作するメニューバー監視ツールを軽量に保つ設計意図を説明している。数MB程度のメモリ使用量などの数値はプロジェクト側の説明であり、独立測定値ではない。

## 依存関係

- システム情報の取得にMach、IOKit、sysctl、CoreWLANを使用する。自動更新にはSparkleを使用する。

## 実行条件

- macOS 14以降。IntelまたはApple siliconに対応。READMEでは、配布版は署名・公証済みで、IntelとApple siliconの両方を含むと説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 配布版はairstats.appからDMGを取得し、開いてアプリをApplicationsへ移す。Homebrewの場合は `brew install --cask airstats`。ソースからのビルド例は `Scripts/build.sh release`。

## 変更履歴

- 2026-12-28: 初回登録
