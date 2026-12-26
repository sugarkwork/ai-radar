---
name: "UniHSI"
genre: "3d-motion"
url: "https://github.com/Sage-PhysicalAI/UniHSI"
repo: "Sage-PhysicalAI/UniHSI"
license: "unknown"
stars: 249
language: "Python"
created: "2023-08-17"
updated: "2025-07-15"
forks: 14
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 310528
archived: false
flags: ["unverified"]
risk_notes: "README記載の評価値は著者による報告で、独立再現を確認したものではありません。READMEはサンプリングのランダム性による約10%の変動にも言及しています。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2136907401164960165"]
fetched_at: "2026-12-26T21:01:42.055762+00:00"
---

# UniHSI

## 出来ること

- 言語指示とシーン情報から、人体の関節と物体の部位を対応させた複数段階の接触目標列を作り、シミュレーション上で対話動作を実行する。READMEではLLM Plannerが目標列を生成し、Unified Controllerが段階ごとに実行すると説明している。

## 目的・背景

- 異なる人間とシーンの相互作用を、Chain of Contactsという共通形式で扱う研究フレームワーク。READMEはScenePlanデータセットを学習・評価用に収集したと説明している。

## 依存関係

- README記載の手順ではIsaac Gymを先に導入し、その後 `pip install -r requirement.txt` を実行する。データ準備にはPartNet、ShapeNet V2、ScanNetが案内され、モーションクリップにはSAMPとCIRCLEを使用すると記載されている。

## 実行条件

- READMEにある導入・実行手順はIsaac Gymの導入後に依存関係をインストールし、データを所定のディレクトリ構成に配置するもの。デモは `sh demo_scannet.sh`、学習・評価は各シェルスクリプトで実行する。READMEには対応OSや必要なハードウェアの明記を確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Isaac Gymを公式サイトから取得してREADMEの導入手順に従う。
2. `pip install -r requirement.txt` を実行する。
3. READMEのData Preparationに従って必要なデータを配置する。
4. `sh demo_scannet.sh` でデモを実行する。

## 変更履歴

- 2026-12-26: 初回登録
