---
name: "Espalier-2.1"
genre: "3d-motion"
url: "https://github.com/overyonder/espalier"
flags: ["unverified"]
risk_notes: "手順とVRAM・所要時間はREADMEに記載された作者側の説明・測定値で、独立検証はありません。添付READMEの範囲では、OS、依存関係のバージョン、導入手順、利用条件を確認できません。 GitHub APIでライセンスを確認できていません。"
repo: "overyonder/espalier"
stars: 22
forks: 4
open_issues: 0
size_kb: 6018
language: "Python"
created: "2026-10-14"
updated: "2026-11-10"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 47
commit_cadence: "monthly"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2132838087923261812"]
fetched_at: "2026-12-26T08:47:28.473647+00:00"
---

# Espalier-2.1

## 出来ること

- READMEによると、単一の参照画像からGLB形式の3D素材を生成します。形状生成後にUV展開し、TRELLIS.2でベースのPBRテクスチャを作成、最大15視点のペイントを投影してテクスチャを仕上げる構成です。

## 目的・背景

- READMEは、形状再構成と表面の見た目・複数視点投影を分離する設計を説明しています。高解像度生成時のメモリ使用について、ステージごとにモデルや割り当てを扱い、各段階を子プロセスで実行するとしています。

## 依存関係

- READMEに記載された構成要素は、RMBG-2.0、Hunyuan3D-2.1、FlashVDM、`diso`、Hi3D v1.0、CuMesh、xatlas、Microsoft TRELLIS.2、Real-ESRGAN SDKです。詳細な依存バージョンや導入条件は添付READMEの範囲では確認できません。

## 実行条件

- READMEはRTX 5070 Ti（16 GB VRAM）でのベンチマークを記載しています。ペイント方式としてCodex GPT-Image、ローカルFLUX、ペイントなしを説明し、GPT方式はローカルのCodex認証情報を使うとしています。対応OSや必要なアカウント・利用条件の全容は添付READMEの範囲では確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の処理順は、(1) RMBG-2.0で背景を切り抜く、(2) Hunyuan3D-2.1で形状を生成、(3) `diso`で表面抽出、(4) Hi3Dで精細化、(5) CuMeshで修復・削減、(6) CuMeshとxatlasでUV展開、(7) TRELLIS.2で4096×4096のベースPBRアトラスを作成、(8) 複数視点のペイントをアップスケールして投影、(9) 細部を復元してGLBを書き出す、です。READMEにはペイント方式や`--upscale`、`--paint-base`などの設定も記載されています。

## 変更履歴

- 2026-12-26: 初回登録
