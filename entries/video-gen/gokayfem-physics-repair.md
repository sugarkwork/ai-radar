---
name: "Physics Repair"
genre: "video-gen"
url: "https://github.com/gokayfem/physics-repair"
flags: ["unverified"]
risk_notes: "unverified。実用性・再現性は未確認。H3の具体的な利用条件、依存関係、リポジトリ全体のライセンスは添付READMEでは不明。 GitHub APIでライセンスを確認できていません。"
repo: "gokayfem/physics-repair"
stars: 9
forks: 4
open_issues: 0
size_kb: 30838
language: "GLSL"
created: "2026-12-16"
updated: "2026-12-16"
archived: false
license: "unknown"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/dextune/status/2134106446304264450"]
fetched_at: "2026-12-22T14:55:13.261144+00:00"
---

# Physics Repair

## 出来ること

- 物理表現に誤りを含むH3動画、補正用シェーダー参照、参照からH3が再生成した動画を比較できる。道路の起伏、円軌道、跳ね返りなど11件の作例にシーンソースと動画へのリンクがある。

## 目的・背景

- 作者は、物理的に不自然な動きをシェーダーで表現した参照に沿って再生成する方法を紹介している。補正結果の一般的な成功率は未確認。

## 依存関係

- 工程にH3とシェーダーを使用する。具体的なソフトウェアのバージョンや導入依存関係は添付READMEに記載なし。

## 実行条件

- シェーダーのレンダリング手順はMETHOD.mdへのリンクに案内されている。添付READMEだけではOSや必要な計算資源を確定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに示された流れは、物理表現に誤りを含むH3動画を用意し、補正した動きをシェーダー参照として作成し、その参照からH3でショットを再生成する。Before・Shader・Afterの比較で確認する。レンダリングの詳細はMETHOD.mdを参照する。

## 変更履歴

- 2026-12-22: 初回登録
