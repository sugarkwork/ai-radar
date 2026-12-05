---
name: "LingBot-Navi"
genre: "other"
url: "https://github.com/Robbyant/lingbot-navi"
repo: "Robbyant/lingbot-navi"
stars: 43
forks: 2
open_issues: 1
size_kb: 113773
language: "Python"
created: "2026-11-26"
updated: "2026-11-26"
archived: false
license: "Apache-2.0"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・実行条件。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/rosclaw_io/status/2126162810115657757"]
fetched_at: "2026-11-27T06:14:03.839074+00:00"
---

# LingBot-Navi

> 出典の確認日時: 2026-11-27 06:13 UTC ～ 2026-11-27 06:14 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- 過去の観測、現在の画像、言語を空間記憶で結び、物体のグラウンディング、画像位置特定、空間質問応答、3D経路予測を行う構成です。READMEには空間記憶の構築、各タスクのデモ、局所プランナーによる経路実行の例があります。

## 目的・背景

- 連続したロボットナビゲーションで、過去の観測を使って現在の視界外にある目標を理解し到達する課題に取り組むプロジェクトです。READMEは、再構成した実世界の職場シーンのデータセットと、連続するナビゲーション目標間で記憶を再利用するベンチマークも紹介しています。

## 依存関係

- READMEによると、空間記憶の例と閉ループ評価で固定バージョンのlingbot-mapを使用します。空間記憶の構築例ではLingBot-MapとQwen3.5-4Bを使用します。

## 実行条件

- README記載の要件はLinux x86_64、Python 3.10以降、NVIDIA GPUです。レンダリングにはCUDA 12.8 ToolkitとC++コンパイラが必要です。モデル重みとデータを別途配置し、実行する機能に必要なアセットを準備します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのInstallationに従い、リポジトリをcloneしてPython 3.10のconda環境を作成し、`python install.py`を実行します。Quick Start用にLingBot-NaviとLingBot-Mapの重み、必要なデータをREADME記載の`ckpts/`および`datasets/`構成に配置します。空間記憶の例は`LINGBOT_GS_ASSET`に3DGSのPLYファイルを指定し、`python -m examples.build_spatial_memory --gs-asset "$LINGBOT_GS_ASSET" --output-dir outputs/demo/spatial_memory`で実行します。

## 変更履歴

- 2026-12-05: 初回登録
