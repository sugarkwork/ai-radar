---
name: "PoseCap"
genre: "3d-motion"
url: "https://github.com/CorridorTech/PoseCap"
repo: "CorridorTech/PoseCap"
license: "Apache-2.0"
stars: 291
language: "Python"
created: "2026-06-11"
updated: "2026-11-02"
forks: 24
open_issues: 11
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 45793
archived: false
flags: ["unverified"]
risk_notes: "READMEはWindows 10/11、Blender 4.2 LTS以降を現行対象として記載。PEARはNVIDIA/CUDAとドライバーR570以降が必要で、RTX 3080で適格確認済みとされる。MediaPipe LiteはCPU優先の経路として記載されている。実際の環境での動作はこの審査では確認していない。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/cutetoxicguy/status/2135639044985852144"]
fetched_at: "2026-12-23T20:00:18.763733+00:00"
---

# PoseCap

## 出来ること

- READMEによると、PoseCapはBlender上でウェブカメラや動画からマーカーレスの全身ポーズを取得し、キャラクターに適用するツール。Blender拡張機能でライブストリームの開始・停止、タイムラインへの記録、単一ポーズの取得を行う。MediaPipe LiteはCPU優先のキャプチャー経路として記載されている。

## 目的・背景

- モーションキャプチャースーツやマーカー、外部モーションキャプチャーソフトを使わずに、Blenderで人物の全身アニメーションを扱う用途を掲げている。Corridor Digitalとの共同開発とREADMEに記載。

## 依存関係

- README記載の構成では、別プロセスのエンジンブリッジがポーズを推定し、ローカル接続でBlender拡張機能へ送る。PEAR経路はNVIDIA/CUDAを使用。SMPL系ボディモデルはPoseCapに同梱されず、利用者自身がMPIのライセンス条件に従って入手する。

## 実行条件

- READMEの現行対象はWindows 10/11、Blender 4.2 LTS以上（5.x対応）、Python 3.11。MediaPipe LiteはCPU優先でGPU不要。PEARはNVIDIA/CUDA、ドライバーR570以降が必要とされ、RTX 3080で適格確認済み。RTX 50シリーズはv1.0.7以降対応、GTX 10シリーズ以前は非対応と記載。SMPL系ボディモデルの利用条件は各モデルのライセンスに従う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の案内に沿う場合、1) GitHubの最新リリースからWindowsインストーラーを取得して実行する。READMEはインストーラーが署名なしであること、および実行前にダウンロード確認手順を読むよう案内している。2) READMEからリンクされるGetting Startedガイドに従い、ボディモデルとキャラクターを設定してライブキャプチャーを開始する。ガイド本文そのものは今回の入力資料に含まれていないため、個別の画面操作や設定値は確認していない。

## 変更履歴

- 2026-12-23: 初回登録
