---
name: "ForceEdit"
genre: "image-gen"
url: "https://github.com/ming053l/ForceEdit"
repo: "ming053l/ForceEdit"
license: "unknown"
flags: ["unverified"]
risk_notes: "READMEは長期編集での画質維持や速度向上などを報告しているが、この確認では独立再現していない。ライセンスはREADMEのバッジがApache-2.0を示す一方、取得済みGitHub API情報はunknownで、LICENSE本文も未確認。 GitHub APIでライセンスを確認できていません。"
stars: 7
forks: 0
open_issues: 0
size_kb: 119783
language: "Python"
created: "2026-12-05"
updated: "2026-12-16"
archived: false
commits_30d: 70
commits_90d: 70
commit_cadence: "daily"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/S1MP23503787/status/2131539616188502133"]
fetched_at: "2026-12-27T15:14:49.465443+00:00"
---

# ForceEdit

## 出来ること

- 公式READMEによると、ForceEditは複数回の画像編集で未編集領域や構造の変化を抑えることを狙う手法。学習を伴うDebiased Self-Forcing（DSF）と、学習不要の推論時アンカー処理Progressive Anchor Blending（PAB）を説明している。READMEにはPython API、CLI、コミュニティ製ComfyUIノードの案内がある。

## 目的・背景

- READMEは、多段編集を重ねると未編集領域が変化したり画像が劣化したりする問題を挙げ、DSFとPABで対処する設計を説明している。性能や長期編集時の維持に関する数値はREADME掲載者の報告であり、独立確認済みの結果ではない。

## 依存関係

- READMEのQuick Startはリポジトリをcloneして`pip install -e .`を実行する手順を示す。Python例では`torch`、PIL、`diffusers`の`Flux2KleinPipeline`を使用し、モデルを`cuda`へ配置している。

## 実行条件

- READMEの例はFLUX.2-klein-9Bを使い、`torch_dtype=torch.bfloat16`でCUDAへ配置する。入力画像を読み込み、編集指示のリストを`ForceEditSession.run_chain`へ渡す。READMEには別バックボーンや動画用セッションの例もあるが、必要な計算資源や環境別の実行可否はここで確認できていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の基本手順は、`git clone https://github.com/ming053l/ForceEdit.git`、リポジトリへ移動、`pip install -e .`。続いてREADMEのPython例のようにパイプラインを読み込み、`ForceEditSession`を作成して編集指示列を`run_chain`へ渡す。

## 変更履歴

- 2026-12-27: 初回登録
