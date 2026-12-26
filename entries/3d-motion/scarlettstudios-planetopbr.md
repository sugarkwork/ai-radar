---
name: "PlaneToPBR"
genre: "3d-motion"
url: "https://github.com/ScarlettStudios/PlaneToPBR"
repo: "ScarlettStudios/PlaneToPBR"
license: "GPL-3.0"
stars: 27
language: "Python"
created: "2026-02-21"
updated: "2026-10-31"
forks: 1
open_issues: 2
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 17
size_kb: 109677
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能・無料・ログイン不要・送信データの説明は作者による記述で、独立検証は未確認。Blender 5.1以降が対象で、4.2〜5.0はv1.0.2を使うと記載。画像はHugging Face上のリモート推論サービスへ送信される。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2133072128752935303"]
fetched_at: "2026-12-26T04:37:21.278975+00:00"
---

# PlaneToPBR

## 出来ること

- READMEによると、選んだ画像からDiffuse、Normal、Roughness、Depth、プロンプトによるsegmentation maskを生成し、スケール調整済みの平面とマテリアルを作成する。作者はこれを単一画像からのPBR plane生成と説明している。

## 目的・背景

- 参照画像からBlenderで使えるテクスチャ付き平面を手早く作る用途として説明されている。生成後にSubdivisionとDisplacementを調整する例もREADMEにある。

## 依存関係

- READMEはCLIPSegをテキスト誘導セグメンテーション、DeepBumpをNormal・Roughness生成、MiDaSをDepth推定に使うモデルとして挙げている。具体的なローカル依存パッケージや必要な環境設定はREADMEに記載がない。

## 実行条件

- Blender 5.1以降に対応。Blender 4.2〜5.0ではv1.0.2を使うようREADMEに記載されている。選択画像をHugging Face上のリモートAI推論サービスへ送信する。READMEはログイン不要・無料と述べているが、独立確認はしていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- BlenderのEdit → Preferences → Get ExtensionsからInstall from Diskを選び、PlaneToPBR.zipを指定して拡張機能を有効化する。3D ViewportのサイドバーにあるPlaneToPBRパネルで、必要ならセグメンテーション用プロンプトを入力し、画像を選択してGenerate PBR (HuggingFace)を押す。

## 変更履歴

- 2026-12-26: 初回登録
