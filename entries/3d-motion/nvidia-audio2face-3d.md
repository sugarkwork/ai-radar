---
name: "NVIDIA Audio2Face-3D"
genre: "3d-motion"
url: "https://github.com/NVIDIA/Audio2Face-3D"
repo: "NVIDIA/Audio2Face-3D"
license: "unknown"
stars: 667
language: "unknown"
created: "2025-09-16"
updated: "2025-09-24"
forks: 82
open_issues: 2
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 631
archived: false
flags: ["unverified"]
risk_notes: "READMEは各コンポーネントの性能や効果を説明しているが、独立した実測結果は提示されていない。記載された効果はNVIDIAの説明として扱う。リポジトリ全体のライセンスはAPI計測値で不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/AKhomssi/status/2137294449017286801"]
fetched_at: "2026-12-27T23:44:14.086410+00:00"
---

# NVIDIA Audio2Face-3D

## 出来ること

- NVIDIAのREADMEによると、Audio2Face-3Dは録音済み音声とリアルタイムストリームから3D顔アニメーションを生成し、音声に基づくリップシンクと、話し方の調子から推定する感情表現を出力する。顔の動きはメッシュ変形、ジョイント変換、またはブレンドシェイプ重みで駆動できる。これらはREADMEに記載された機能説明であり、独立実測ではない。

## 目的・背景

- 音声に同期したキャラクターの顔演技を制作・実行するための技術群。READMEはSDK、学習フレームワーク、MayaおよびUnreal Engine 5向けプラグイン、事前学習済みモデル、サンプルデータを案内している。

## 依存関係

- READMEはSDKについてNVIDIA GPUによるハードウェア加速とCPUフォールバックを説明している。対象リポジトリ全体に共通する依存関係はREADMEの提示範囲から確認できない。

## 実行条件

- READMEではSDKをC++ライブラリとし、ソースコード形式としてC++およびPythonを記載している。個別コンポーネントごとのOS、GPU要件、バージョン条件は提示されたREADME範囲では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEは複数の公式コンポーネントと配布先への案内ページとして機能する。具体的な導入・実行手順は提示されたREADME範囲では確認できない。

## 変更履歴

- 2026-12-27: 初回登録
