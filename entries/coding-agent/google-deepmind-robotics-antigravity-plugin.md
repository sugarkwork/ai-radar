---
name: "Robotics for Google Antigravity"
genre: "coding-agent"
url: "https://github.com/google-deepmind/robotics-antigravity-plugin"
flags: ["unverified"]
risk_notes: "実機で安全に動作することはシミュレーションの成功だけでは保証されないとREADMEに記載。実機を動かす前に物理ロボット向け安全規則を確認すること。"
repo: "google-deepmind/robotics-antigravity-plugin"
stars: 620
forks: 56
open_issues: 9
size_kb: 48060
language: "Python"
created: "2026-11-16"
updated: "2026-12-18"
archived: false
license: "Apache-2.0"
commits_30d: 11
commits_90d: 16
commit_cadence: "weekly"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2135696671224799604"]
fetched_at: "2026-12-24T05:53:14.553397+00:00"
---

# Robotics for Google Antigravity

## 出来ること

- Google Antigravity向けに5種類のロボット工学プラグインを提供する。READMEでは、プラグイン選択、MuJoCoでのシーン構築・ポリシー学習・制御器テスト、ロボットアームのカメラ校正・動作計画・制御、動画からのジェスチャー模倣、3Dプリント可能な部品の設計とテストを案内している。

## 目的・背景

- READMEによると、エージェントにスキルとスクリプトを提供し、シミュレーションでタスクをテストしてからハードウェアで実行することを目指す。ロボットがなくても開始できるとしている。

## 依存関係

- READMEでは、ライブMuJoCo StudioビューアーにPython 3.11以上とmujoco>=4.0.1が必要とされている。GitHubからインストールする場合、MuJoCo APIスキルは別途npxで追加する手順が記載されている。

## 実行条件

- Google Antigravity MarketplaceまたはGitHubからRobotics Overviewをインストールして開始する手順がある。全5プラグインのインストールコマンドもREADMEに掲載。実機利用については、物理ロボットの安全規則を読み、ロボットのそばにいて作業空間を空け、電源を切れる手段を手元に置くよう求めている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick startではRobotics OverviewをMarketplaceまたはGitHubからインストールし、実現したいタスクを説明して適切なプラグインを尋ねる。例として、動画の動きをNaoに模倣させるためにどのプラグインを入れるべきか尋ねるプロンプトが示されている。

## 変更履歴

- 2026-12-24: 初回登録
