---
name: "Unsplat"
genre: "3d-motion"
url: "https://github.com/bhqanhuit/unsplat"
repo: "bhqanhuit/unsplat"
license: "MIT"
stars: 134
language: "Python"
created: "2026-12-12"
updated: "2026-12-13"
forks: 13
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 247286
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された機能・デモ・効果は作者の説明で、独立した実機検証は未確認。再構築品質、ロボット学習への有効性、実用性と再現性は未確認。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2132671738618224984"]
fetched_at: "2026-12-26T11:32:31.979468+00:00"
---

# Unsplat

## 出来ること

- READMEによると、3D Gaussian Splatting captureをBlender内でオブジェクトごとに再構築し、各オブジェクトに個別の見た目、物理形状、編集可能なmaterialを設定して、Isaac Sim用のUSD sceneとして出力する。物理materialのfriction、bounciness、density等を編集するweb editorも含む。これらはREADMEの説明であり、独立検証は未確認。

## 目的・背景

- READMEは、3DGS captureの見た目と単一の衝突meshの不一致がシミュレーション上の問題になると説明し、壁・椅子・車・木などを別々の編集可能なobjectとして再構築する目的を示す。

## 依存関係

- READMEに記載された手順では、captureの再構築にBlender MCP connectorとBlenderを使う。editorの起動はPython 3のみと記載。USDZ exportにはBlender 4.5とsceneのUSDが必要。

## 実行条件

- README記載のeditor起動例は `python3 app/serve.py 8081`。captureの再構築ではBlenderをBlender MCP connector経由で開き、`SKILL.md`とcapture（3DGS file、または写真・pose・collision mesh）をagentに渡す。Blender 4.5が必要なのはREADME上ではUSDZ export。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: 1) BlenderをBlender MCP connectorで開き、`SKILL.md`とcaptureをagentに渡す。2) agentが`scenes/<name>/explore.md`を作成してsceneを構築し、`tools/check_render.py`で参照写真と比較・調整する。3) README記載の`tools/export_usd_scene.py`等を使ってUSDを出力する。READMEは、agentがcapture自身のcameraからsceneをrenderして参照写真と比較し、差の大きい箇所を修正する反復手順も説明している。

## 変更履歴

- 2026-12-26: 初回登録
