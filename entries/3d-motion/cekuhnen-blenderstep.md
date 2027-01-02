---
name: "Blender STEP"
genre: "3d-motion"
url: "https://github.com/cekuhnen/BlenderSTEP"
repo: "cekuhnen/BlenderSTEP"
license: "GPL-3.0"
stars: 23
language: "unknown"
created: "2026-11-01"
updated: "2026-11-01"
forks: 1
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 26
size_kb: 177986
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: GitHub APIのライセンス表示はGPL-3.0だが、READMEはGPL-3.0-or-laterとしている。提供資料にLICENSE本文がないため、差の理由や適用条件は確認できない。 GitHub APIのライセンス表示はGPL-3.0、READMEの記載はGPL-3.0-or-laterです。LICENSE本文は提供されていないため、適用条件は確定できません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/dextune/status/2126496304822112512"]
fetched_at: "2027-01-02T01:40:43.126020+00:00"
---

# Blender STEP

## 出来ること

- 公式READMEによると、STEPファイルの各ボディを実寸のCADオブジェクトとして読み込み、表示用にテッセレーションできます。メッシャーはAuto、Fast、Kernelから選べ、表示品質はDraft、Normal、Fineです。Zebra、Highlight Lines、Environment Image、High Qualityによる診断表示を選べます。Bake to Meshでは現在の表示メッシュを通常のBlenderメッシュに変換し、正確なCAD形状データを破棄します。

## 目的・背景

- STEP形状をBlender内で表示・確認し、必要に応じて通常メッシュへ変換するアドオンとしてREADMEに説明されています。READMEではBake to Meshの用途例として3Dプリントや後続ツールを挙げています。

## 依存関係

- READMEには、アドオンがSMLibをsmlibpy経由で使用するとあります。smlibpyのWindows、macOS、Linux向けwheelをアドオンに同梱し、OSに合うwheelを選択すると記載されています。

## 実行条件

- README記載の要件はBlender 5.2以降、Python 3.13です。対応プラットフォームはWindows x64、macOS（Apple Silicon / Intel）、Linux x64 / ARM64です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- BlenderのEdit → Preferences → Extensions → Install from Disk…からアドオンフォルダーを選択します。3D Viewportのサイドバー（N）のSTEPカテゴリでSTEPを読み込み、メッシャーと表示品質を設定し、診断表示で確認してからBake to Meshを実行します。

## 変更履歴

- 2027-01-02: 初回登録
