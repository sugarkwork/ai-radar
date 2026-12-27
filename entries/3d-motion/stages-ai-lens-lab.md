---
name: "STAGES Lens Lab"
genre: "3d-motion"
url: "https://github.com/STAGES-AI/lens-lab"
repo: "STAGES-AI/lens-lab"
license: "GPL-3.0"
stars: 23
language: "Python"
created: "2026-12-24"
updated: "2026-12-24"
forks: 2
open_issues: 0
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 10479
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Machinedelusion/status/2137233799301972183"]
fetched_at: "2026-12-27T19:54:42.939793+00:00"
---

# STAGES Lens Lab

## 出来ること

- BlenderのNサイドバーで、カメラのDolly・Orbit・Jibリグ、レンズ・絞り・フォーカス、センサー形式、フィルム／プリント／デジタルの色調設定や光学効果を操作する。READMEは69のカメラ形式、441のレンズ選択肢、147のフィルム・プリント・デジタルプロファイルを掲載。カメラ移動と設定をUSD、After Effects用JSX、JSONなどへ書き出す手順も案内している。

## 目的・背景

- カメラ移動やレンズ設定を編集可能なBlenderシーン内で扱い、コンポジター処理を確認しながらポストプロダクション用に受け渡すためのツール。READMEによると、公開焦点距離・センサー寸法をカメラモデルの基準とし、フィルム曲線と光学処理は作者独自の解釈。フィルム名は見た目の説明であり、分光特性や実験室精度の主張ではない。

## 依存関係

- README記載の依存関係情報なし。

## 実行条件

- Blender 5.2以降。READMEではオフライン動作と記載。v1.2.0のZIPをBlenderのPreferences → Add-ons → Install from Diskから導入し、有効化して使用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Releasesからlens_lab-1.2.0.zipを入手し、BlenderのEdit → Preferences → Add-ons → Install from Diskで導入して有効化する。2. 3D ViewportでN → Lens Labを開き、被写体にフォーカス対象を設定する。3. Camera rigでOrbitを選び、Spherical 50 mmを設定する。フレーム1でArc 0°、フレーム49でArc 24°にして、それぞれKey moveを押す。4. Film stocks & printからEastman Double-X · 5222を選び適用、コンポジティングを有効にしてレンダーする。

## 変更履歴

- 2026-12-27: 初回登録
