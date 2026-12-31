---
name: "Zokko Cat 3D"
genre: "3d-motion"
url: "https://github.com/zokko-dev/zokko-cat-3d"
repo: "zokko-dev/zokko-cat-3d"
license: "MIT"
stars: 15
language: "TypeScript"
created: "2026-12-29"
updated: "2026-12-30"
forks: 3
open_issues: 0
commits_30d: 18
commit_cadence: "weekly"
commits_90d: 18
size_kb: 26607
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿は79種類の日常動作とするが、READMEは全体を110 animationsと記し、Blender配布物およびGLBの内訳を92 actions/animationsとしている。 投稿文の「79套日常动作」はREADMEの記載と一致しない。READMEでは全体を110 animationsとし、Blender配布物とGLBには92 actions/animationsと記載。ブラウザー版はChrome上のApple M5 Proのみ確認済みで、他環境は未検証。Blender配布物の個別の利用条件・形式別ライセンスはREADMEでは確認できない。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/BeyondTheBoxCN/status/2138145556971098161"]
fetched_at: "2026-12-31T07:12:42.923302+00:00"
---

# Zokko Cat 3D

## 出来ること

- READMEによると、猫の3D素材にはリアルな毛、手描き風、軽量版の3スタイルがあり、共通のスケルトンとモーションを使う。歩行・走行・ジャンプ・毛づくろい・伸び・睡眠などの動作を収録。ブラウザー版では8種類の毛色なども利用できる。配布一覧にはBlender 5.3用ファイル（リグ、コントロール、92アクション、マテリアル、毛）、FBX一式、97ボーン・92アニメーション入りGLBが記載されている。

## 目的・背景

- ブラウザーやUnreal Engineで使える日本の家猫の3D素材。READMEでは、毛・テクスチャ・リグ・モーションをPythonとBlenderのスクリプトで生成し、Web版とUnreal Engine 5.9版を同じソースから出力すると説明している。

## 依存関係

- 再構築にはBlender 5.3、uv、macOSが必要とREADMEに記載。ブラウザー版のローカル起動にはNode.js 22以降が必要。Unreal版はUnreal Engine 5.9が必要。

## 実行条件

- ブラウザー版はWebGPU対応ブラウザーで利用でき、WebGPUがない場合は簡易な毛表現にフォールバックするとREADMEに記載。Unreal版はMac向けで、Windowsでは未テスト。README記載のブラウザー版テスト環境はChrome上のApple M5 Proのみ。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Blender用素材はGitHub Releasesから `zokko-cat-3d-blender.zip` を取得して展開する。READMEの配布一覧ではBlender 5.3用ファイルとして案内されている。

## 変更履歴

- 2026-12-31: 初回登録
