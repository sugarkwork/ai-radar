---
name: "2d-shadows-demo-godot"
genre: "other"
url: "https://github.com/jess-hammer/2d-shadows-demo-godot"
repo: "jess-hammer/2d-shadows-demo-godot"
flags: ["unverified"]
risk_notes: "元投稿にある月光の前方積分、深度別の遮蔽処理、法線補正は添付READMEでは確認できない。このリポジトリの実装としては扱わない。性能評価は作者のM1 MacBook Proでの報告であり、高解像度ではフレームレートの問題が報告されている。"
stars: 112
forks: 7
open_issues: 2
size_kb: 36
language: "GDShader"
created: "2024-02-05"
updated: "2026-10-03"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 1
commit_cadence: "stale"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/BeyondTheBoxCN/status/2136100598919369176"]
fetched_at: "2026-12-25T00:57:19.533664+00:00"
---

# 2d-shadows-demo-godot

## 出来ること

- Godotの2Dシェーダーで方向性のある影を描画する。影の色・長さ・角度・柔らかさを変更でき、マテリアルのシェーダーパラメーターにあるグラデーションを調整すると硬い影も表現できる。

## 目的・背景

- Godotが提供する符号付き距離場（SDF）を利用して、2Dの方向性シャドウを実装するデモ。READMEではGodot公式技術記事をシェーダーコードの参考元として挙げている。

## 依存関係

- Godotの2D SDF機能を使用する。READMEのクレジットではピクセルアート素材の出典にSprout Lands Asset Packを挙げている。素材の利用条件はREADMEに記載されていない。

## 実行条件

- Godot 4.7で構築。2D SDFのScaleを高くすると精度とカメラ移動時の安定性が向上する一方、処理負荷が増えると作者は説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Godot 4.7でデモプロジェクトを開く。
2. マテリアルのシェーダーパラメーターで影の色・長さ・角度・柔らかさを調整する。
3. 硬い影にする場合はグラデーションを調整する。
4. 解像度が高い環境で性能に問題が出た場合は、プロジェクト設定の2D SDFのOversizeとScaleを確認する。

## 変更履歴

- 2026-12-25: 初回登録
