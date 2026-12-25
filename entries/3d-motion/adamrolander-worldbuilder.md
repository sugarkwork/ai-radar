---
name: "WorldBuilder"
genre: "3d-motion"
url: "https://github.com/AdamRolander/WorldBuilder"
repo: "AdamRolander/WorldBuilder"
license: "unknown"
stars: 19
language: "Python"
created: "2025-08-31"
updated: "2026-11-23"
forks: 1
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 79
size_kb: 100622
archived: false
flags: ["unverified"]
risk_notes: "READMEはブラウザー表示例が数回の手直し後の結果と説明している。生成品質やBlender上での再現性は独立検証されていない。README本文がQuick Start途中までのため、具体的なセットアップ条件・依存関係・手順の詳細はこの資料から確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/cutetoxicguy/status/2136356278767100216"]
fetched_at: "2026-12-25T17:15:44.060330+00:00"
---

# WorldBuilder

## 出来ること

- READMEによると、室内写真1枚を入力し、家具や物体ごとのテクスチャ付きメッシュと、写真に合わせた床・壁・天井を含む3Dシーンを生成する。物体は融合されず個別のメッシュとして扱われ、移動・削除・物理設定が可能と説明されている。Blenderアドオン、MuJoCo向け出力、GLB出力、ブラウザー表示に対応すると記載されている。

## 目的・背景

- 写真の室内を、ブラウザーやVRで確認・編集したり、シミュレーターへ読み込んだりできるシーンにすることを目的としている。READMEは、各物体を別メッシュとして出力し、床・壁・天井を写真から構成すると説明している。

## 依存関係

- READMEが挙げる処理系は、物体検出にQwen3-VLまたは任意のGemini、インスタンス分割にSAM 3、物体メッシュ再構成にSAM 3D Objects、シーン全体のpoint map推定にMoGe。後段のレイアウト、配置、室内テクスチャ、出力はWorldBuilder独自コードとされる。詳細なパッケージ依存関係は提示されたREADME本文から確認できない。

## 実行条件

- README冒頭には、ローカル実行ではNVIDIA GPUを使い、Geminiによるクラウド検出は任意とある。Python 3.11の表記がある。詳しいOS、GPU要件、インストール条件は提示されたREADME本文では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの概要に沿った流れは、室内写真を入力し、物体を検出・分割して各物体のメッシュを再構成し、point mapから部屋の構造と物体配置を組み立て、ブラウザー用シーンやGLB等へ出力する。具体的なコマンドやBlenderへの読み込み手順は、提示されたREADME本文に含まれていない。

## 変更履歴

- 2026-12-25: 初回登録
