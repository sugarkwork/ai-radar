---
name: "Jiggle Physics"
genre: "3d-motion"
url: "https://github.com/naelstrof/blender-jiggle-physics"
repo: "naelstrof/blender-jiggle-physics"
license: "GPL-3.0"
flags: ["unverified"]
risk_notes: "README記載の機能・手順について、実用上の効果や再現性は独立に確認していない。"
stars: 128
forks: 10
open_issues: 28
size_kb: 2683
language: "Python"
created: "2025-05-28"
updated: "2026-08-16"
archived: false
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-07"
first_seen: "2026-12-07"
sources: ["https://x.com/kenonews/status/2129367743317069850"]
fetched_at: "2026-12-07T06:38:54.055232+00:00"
---

# Jiggle Physics

## 出来ること

- 公式READMEでは、Blender上でアニメーション再生中に調整できるジグル物理、Verlet積分によるシミュレーション、ボーンのスクワッシュ・ストレッチ、スケールしたEmptyとの衝突および限定的なメッシュ衝突、シミュレーションと静止ポーズのオーバーレイ表示を挙げている。READMEによると、メッシュ衝突は限定的で、反発と摩擦には対応しない。

## 目的・背景

- READMEによると、Wiggle 2アドオンのフォークで、複数の改善を加えている。

## 依存関係

- READMEに記載された導入条件はBlender 4.2以上。その他の依存関係はREADMEで確認できない。

## 実行条件

- Blender 4.2以上が必要。README記載の機能と制約は投稿者による説明であり、独立した動作確認は行っていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: Releasesから最新のZIPを取得してBlenderのユーザー設定からインストールする。3DビューポートでNキーを押し、Animationタブ内のJiggle Physicsを開く。シーンのジグルを有効にし、Pose Modeで対象ボーンを選択して「Jiggle Bone」を有効にする。ボーンの位置と回転に `i` キーでキーフレームを追加し、ジグルのレストポーズを設定する。レンダー前にはベイクが必要で、READMEによるとレンダー中はジグルが無効になる。

## 変更履歴

- 2026-12-07: 初回登録
