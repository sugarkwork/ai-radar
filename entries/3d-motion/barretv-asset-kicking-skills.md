---
name: "Asset Kicking Skills"
genre: "3d-motion"
url: "https://github.com/barretV/asset-kicking-skills"
repo: "barretV/asset-kicking-skills"
license: "MIT"
stars: 13
language: "Python"
created: "2026-11-23"
updated: "2026-12-11"
forks: 1
open_issues: 0
commits_30d: 19
commit_cadence: "weekly"
commits_90d: 28
size_kb: 2829
archived: false
flags: ["unverified"]
risk_notes: "READMEにある所要時間・品質スコア・VRAM条件は作者の説明で、独立した実測ではない。詳しい再現手順はREADMEからリンクされた個別スキル文書にあり、この候補入力では確認できていない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2131207350572720444"]
fetched_at: "2026-12-27T21:27:54.373448+00:00"
---

# Asset Kicking Skills

## 出来ること

- READMEでは、Blenderのブロックアウト画像などをもとにしたコンセプトアート制作、画像から3Dスカルプトへの変換、スカルプトの整理、SkinTokensによるリギング、Blenderでのアニメーション制作を紹介している。README上の説明では、生成した形状をそのまま使う経路と、形状を測定の参照にして手作業モデルを整える経路がある。

## 目的・背景

- ローカル環境でゲーム向けのアート、3Dモデル、アニメーション、効果音を作るためのエージェント向けスキル集。作者は6 GBのノートPC GPUで構築・テストしたとREADMEに記載している。

## 依存関係

- READMEはTRELLIS.2、任意でHi3D、SkinTokens、ComfyUI内のBiRefNet、Blenderなどを挙げている。個別スキルの詳細な依存関係や導入条件は、この入力に含まれるREADME本文だけでは確認できない。

## 実行条件

- READMEではローカル実行を案内し、作者の構築・テスト環境として6 GB VRAMのRTX 3060ノートPCを記載している。これは作者の説明であり、他の構成での動作条件を示すものではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内は、コーディングエージェントに「Set up https://github.com/barretV/asset-kicking-skills on this machine. Follow its AGENTS.md.」と依頼するもの。Blenderのブロックアウトを使う例では、スクリーンショットを渡し、形状やポーズを保ってスタイライズしたクリーチャーとして描くよう依頼する。READMEは、3D化ではコンセプト画像からTRELLIS.2でスカルプトを作成し、必要に応じてHi3Dを使い、SkinTokensでリグを作成してBlenderでアニメーションする流れを紹介している。詳細手順はREADMEがリンクする個別スキル文書を参照。

## 変更履歴

- 2026-12-27: 初回登録
