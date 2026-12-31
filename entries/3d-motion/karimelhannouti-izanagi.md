---
name: "IZANAGI"
genre: "3d-motion"
url: "https://github.com/KarimElHannouti/IZANAGI"
repo: "KarimElHannouti/IZANAGI"
license: "unknown"
stars: 93
language: "Python"
created: "2026-12-30"
updated: "2026-12-30"
forks: 11
open_issues: 1
commits_30d: 15
commit_cadence: "weekly"
commits_90d: 15
size_kb: 23231
archived: false
flags: ["unverified"]
risk_notes: "READMEは末尾が「TAPNext++ (Google DeepMind) and Depth Anything V2 Small are und」で途切れているため、追加依存のライセンス条件を確認できない。IZANAGI本体は非商用利用のみ。ActionMesh V2とSuperAnimalも非商用等の独自条件があり、Advanced Skeletonは業務利用に別ライセンスが必要。性能値・動作例はREADMEに記載された限られたクリップでの作者報告で、独立検証ではない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/dextune/status/2138591013304496445"]
fetched_at: "2026-12-31T12:49:14.113430+00:00"
---

# IZANAGI

## 出来ること

- 動画からMaya用のリグ付きキャラクターを作成するツール。READMEによると、入力動画またはActionMesh V2で生成した動くメッシュから、関節・スキンウェイトを推定し、UV付きのクアッドメッシュ、動画の色を使ったテクスチャ、Advanced SkeletonのIK/FKコントロール、編集可能なアニメーションカーブを作る。動物では動画の輪郭や複数の推定情報も用いて動きを補正する。4足動物向けの機能が最も充実しており、指・顔・衣服の関節には未対応。

## 目的・背景

- ActionMesh V2が生成する動くメッシュにはスケルトンやコントロールがないため、IZANAGIがリグ生成と動作転送を行う。READMEは、最初のリグを完成ショットではなく修正の出発点として説明し、見えていない側や一部の足などは手直しが必要な場合があるとしている。

## 依存関係

- Maya、Advanced Skeleton、ActionMesh V2へのアクセスが必要。初回の「Get IZANAGI ready」で約3 GBのライブラリとAIモデルをダウンロードする。4足動物向け処理ではSuperAnimal、Depth Anything、TAPNext++等も使うとREADMEに記載されている。各外部コンポーネントには独自の利用条件がある。

## 実行条件

- READMEの対象表記はWindows、Maya 2023以降。Maya 2025・2027とAdvanced Skeleton 6.580で構築・テストしたとの作者記載がある。動画は1人または1匹を含む鮮明な3〜6秒のクリップが基本。ActionMesh V2利用時はHugging Faceへのサインインが必要。READMEの例では6秒のシマウマ動画の処理にRTX 4060搭載PCで36分かかった。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 配布物のIZANAGIフォルダーを任意の場所に展開する。後から移動した場合はinstall.pyをMayaに再度ドラッグする。2. install.pyをMayaのビューポートへドラッグし、表示された「Get IZANAGI ready」を実行する。3. 動画を選び、ActionMesh V2で動くメッシュを作成して四方向から確認する。4. 「Make my rig」を実行し、結果を再生して跳ねる箇所などを修正する。5. コントロールを試し、修正内容をIZANAGIに反映する。配布物の入手先はREADMEのGitHub Releases。

## 変更履歴

- 2026-12-31: 初回登録
