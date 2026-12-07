---
name: "Blender Animation Retargeting"
genre: "3d-motion"
url: "https://github.com/Mwni/blender-animation-retargeting"
repo: "Mwni/blender-animation-retargeting"
license: "unknown"
stars: 751
language: "Python"
created: "2020-02-27"
updated: "2026-08-09"
forks: 74
open_issues: 14
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 64
archived: false
flags: ["unverified"]
risk_notes: "ライセンスは確認できていません。README記載の操作手順と機能説明は、実用性・再現性を独立検証していません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-07"
first_seen: "2026-12-07"
sources: ["https://x.com/kenonews/status/2129367743317069850"]
fetched_at: "2026-12-07T06:37:38.810431+00:00"
---

# Blender Animation Retargeting

## 出来ること

- 公式READMEによると、このBlenderアドオンは一方のアーマチュアから別のアーマチュアへアニメーションやポーズを転送します。ボーン対応付けとレストポーズの調整を行い、必要に応じて足・手の位置補正やアニメーションのベイクを設定できます。

## 目的・背景

- 異なるアーマチュア間でアニメーションやポーズを転送するためのアドオンです。READMEでは、足の滑りや腕の不自然な動きがある場合に、足・手の位置補正を使えると説明しています。

## 依存関係

- READMEに記載がありません。

## 実行条件

- Blender内でアドオンとしてインストールして有効化します。使用時は、転送元と転送先のアーマチュアがシーンにあり、位置とスケールが合っていることを前提としています。Blenderの対応バージョンはREADMEに記載がありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリをZIPでダウンロードします。
2. Blenderの「Edit > Preferences > Add-ons > Install...」からZIPを選んでインストールし、アドオンを有効化します。
3. シーンに転送元と転送先のアーマチュアを用意し、位置とスケールを合わせます。
4. 転送先アーマチュアを選び、3D View右側の「Retarget」パネルで転送元を「Source」に指定します。
5. 「Create」を押し、転送元と転送先の対応するボーンをマッピングします。同じボーンを複数回マッピングしないようにします。
6. 「Set up」を押し、転送先のポーズを転送元のレストポーズに合うよう調整して「Apply」を押します。READMEでは各ボーンにドライバーが自動作成されると説明しています。

## 変更履歴

- 2026-12-07: 初回登録
