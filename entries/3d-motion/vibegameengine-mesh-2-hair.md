---
name: "mesh-2-hair"
genre: "3d-motion"
url: "https://github.com/vibegameengine/mesh-2-hair"
repo: "vibegameengine/mesh-2-hair"
license: "MIT"
flags: ["unverified"]
risk_notes: "README記載の機能・効果・互換性は独立に検証されておらず、実用性・再現性も未確認。"
stars: 324
forks: 45
open_issues: 10
size_kb: 10984
language: "TypeScript"
created: "2026-12-14"
updated: "2026-12-18"
archived: false
commits_30d: 15
commits_90d: 15
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/MengTo/status/2135237208529666233"]
fetched_at: "2026-12-22T09:05:09.911655+00:00"
---

# mesh-2-hair

## 出来ること

- 公式READMEは、単一メッシュの`.GLB`キャラクターバストから髪・顔ひげのストランドを生成し、ブラウザー上でグルーミングできるツールと説明している。Head Hair、Mustache、Beard、Stubble、Eyebrowの5グループ、7種のスカルプトブラシ、物理シミュレーション、Ogawa Alembic（`.abc`）、`.OBJ`、`.JSON`、`.GLB`への出力を挙げている。これらはREADME上の説明であり、独立した動作確認ではない。

## 目的・背景

- READMEによると、生成モデルやキャラクタースカルプト由来の単一ベイク済みメッシュでは髪が頭部形状に融合し、髪のストランド物理やシェーディングに使いにくい場合がある。髪領域の抽出と頭部・顔の再構築を行い、ストランドのグルームへ変換する目的を掲げている。

## 依存関係

- READMEのバッジはThree.js WebGPUとTSLをレンダラーとして記載している。個別のパッケージバージョンや全依存関係は、確認できたREADME記載範囲では不明。

## 実行条件

- READMEはブラウザー上のWebGPU実行を説明している。対応ブラウザー・GPU要件や詳細な環境条件は、確認できたREADME記載範囲では不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの4段階の説明では、(1) クロマキー処理された肌・衣服を含む`.GLB`を読み込む、(2) 5つの解剖学的ゾーンと成長ルートを確認・調整する、(3) ストランドを生成してブラシでグルーミングする、(4) 物理を試し、`.abc`などへ出力する。これはREADMEが示す概要で、実行手順の再現性は未確認。

## 変更履歴

- 2026-12-22: 初回登録
