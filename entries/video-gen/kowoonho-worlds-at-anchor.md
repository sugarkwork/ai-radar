---
name: "Worlds at Anchor"
genre: "video-gen"
url: "https://github.com/kowoonho/Worlds-at-Anchor"
repo: "kowoonho/Worlds-at-Anchor"
license: "MIT"
stars: 31
language: "Python"
created: "2026-12-06"
updated: "2026-12-18"
forks: 0
open_issues: 1
commits_30d: 20
commit_cadence: "daily"
commits_90d: 20
size_kb: 248748
archived: false
flags: ["unverified"]
risk_notes: "README記載の手順・機能・効果は独立した実機検証をしていない。実行に必要なGPUなどのハードウェア条件はREADMEに明記されていない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Machinedelusion/status/2131918776895471839"]
fetched_at: "2026-12-27T06:39:32.439005+00:00"
---

# Worlds at Anchor

## 出来ること

- 複数エージェントの初期フレーム、カメラ軌跡、キャプションを使い、チャンク単位で動画を生成・評価する。READMEでは、共有3Dアンカーで同じシーン位置を各エージェントの動画トークン間で結び、初期フレームに映らない領域も含めて生成動画の一貫性を保つと説明している。

## 目的・背景

- 複数エージェントが同一シーンを見たとき、視点ごとの生成動画を整合させることを目的とする研究プロジェクト。

## 依存関係

- README記載の導入依存先はWan2.2とMapAnything。チェックポイントとしてWan2.2-TI2V-5B、プロジェクト学習済み重み、キャプション生成用Qwen3-VL-8B-Instructを案内している。

## 実行条件

- READMEの環境構築例はPython 3.10のConda環境とrequirements.txtを使用する。評価・学習はtorchrunで起動する手順が示されている。必要なGPU等のハードウェア条件はREADMEに記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのInstallationに従いリポジトリをcloneし、Python 3.10のConda環境を作成してrequirements.txtを導入、Wan2.2とMapAnythingを設定する。評価はチェックポイント・データセット・キャプションを用意したうえで `python src/scripts/sample.py --config src/configs/eval.yaml` を実行する。設定値は `src/configs/eval.yaml` のevalブロックにある。

## 変更履歴

- 2026-12-27: 初回登録
