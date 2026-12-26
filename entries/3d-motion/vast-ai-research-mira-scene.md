---
name: "Mira-Scene"
genre: "3d-motion"
url: "https://github.com/VAST-AI-Research/Mira-Scene"
repo: "VAST-AI-Research/Mira-Scene"
license: "MIT"
stars: 245
language: "Python"
created: "2026-09-20"
updated: "2026-11-06"
forks: 16
open_issues: 2
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 5
size_kb: 47644
archived: false
flags: ["unverified"]
risk_notes: "READMEでは、第三者コンポーネント・事前学習モデル・データセットにはそれぞれ別のライセンスと利用条件が適用されるとしています。個別の条件と実行環境の詳細は、ここで提供されたREADMEだけでは確認できません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2132535473658888669"]
fetched_at: "2026-12-26T14:44:00.527258+00:00"
---

# Mira-Scene

## 出来ること

- 単一画像から編集可能な3Dシーンを再構成します。READMEによると、インスタンス分割、深度推定、正準座標とボクセルの予測、オブジェクトメッシュ生成、シーン組み立て、環境マップ生成を組み合わせます。推論パイプラインは複数の深度・メッシュバックエンドに対応し、処理の再開とケース単位の複数GPU分割をサポートすると説明されています。

## 目的・背景

- 入力画像に対するオブジェクトの形状・スケール・配置のずれを抑え、画像と整合したピクセル対応のシーン再構成を目指すプロジェクトです。READMEには比較評価表がありますが、評価条件の詳細は評価ガイドを参照するよう案内されています。

## 依存関係

- README本文には依存パッケージの一覧はありません。推論では深度・メッシュの複数バックエンドを利用できると記載されていますが、個々のバックエンドや必要な依存関係は本文だけでは特定できません。

## 実行条件

- READMEは、単一画像からの推論、ケース単位の複数GPU分割、再開可能な段階別パイプラインを案内しています。OS、必要なGPU・VRAM、PythonやCUDAのバージョンなどの具体的な条件は、提供されたREADME本文には記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEから推論ガイド（[英語](https://github.com/VAST-AI-Research/Mira-Scene/blob/main/infer_scripts/README.md)、[中国語](https://github.com/VAST-AI-Research/Mira-Scene/blob/main/infer_scripts/README_zh-CN.md)）を参照してください。README本文には具体的なインストール・実行コマンドはありません。

## 変更履歴

- 2026-12-26: 初回登録
