---
name: "HairFlow NPR"
genre: "other"
url: "https://github.com/silkkk0812-ops/HairFlow-NPR"
repo: "silkkk0812-ops/HairFlow-NPR"
license: "GPL-3.0"
stars: 28
language: "Python"
created: "2026-12-15"
updated: "2026-12-16"
forks: 3
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 5292
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・実行条件。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/dextune/status/2133827102910845292"]
fetched_at: "2026-12-24T06:14:25.129880+00:00"
---

# HairFlow NPR

## 出来ること

- Blenderでヘアメッシュに根元から毛先への方向性UVを自動生成し、原生ノードのNPRヘア材質を設定できる。20種のプリセットや参考画像の色合わせ、素材ライブラリ、対象範囲の限定、材質の復元機能もREADMEに記載されている。

## 目的・背景

- AI生成の実体化ヘア束や通常のヘアメッシュを、二次元風のヘア表現に整えるBlenderアドオンとして説明されている。READMEは方向性UVとプロシージャルな毛髪表現の着想元として、Bilibiliのチュートリアルを挙げている。

## 依存関係

- READMEによると、SciPy 1.16.3の数学ライブラリをインストールZIPに同梱。外部Python環境、ネット接続、APIキーの設定は不要と説明されている。ソースからのビルドでは対応するSciPy wheelを用意するか、build.ps1の-FetchWheelを使う手順が示されている。

## 実行条件

- README記載の対応対象はWindows x64とBlender 5.1.0〜5.1.x。Blender 5.1.2で検証済みとの記載があり、同梱SciPy wheelはPython 3.13向け。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Releasesから拡張ZIPを取得し、Blenderの「編集 → 偏好設定 → プラグイン」から「Install from Disk...」で導入して有効化する。3DビューでNキーを押しHairFlowタブを開く。ヘアオブジェクトを選択し、プリセットを選んで「一鍵生成二次元頭髪」を実行する。発飾と髪が結合している場合は、編集モードで髪の面を選ぶか、材質スロットまたは頂点グループで範囲を指定する。

## 変更履歴

- 2026-12-24: 初回登録
