---
name: "animated-asset-skill"
genre: "3d-motion"
url: "https://github.com/rehan-remade/animated-asset-skill"
repo: "rehan-remade/animated-asset-skill"
license: "MIT"
stars: 39
language: "Python"
created: "2026-09-16"
updated: "2026-09-18"
forks: 6
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 9336
archived: false
flags: ["unverified"]
risk_notes: "READMEの生成時間、費用、40体のバッチ結果は作者の報告で、独立検証は確認できていない。Seedream/Hunyuan-3Dの費用はREADME記載時の概算で、現在の料金や実行条件は不明。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2136522369044758724"]
fetched_at: "2026-12-26T08:16:51.802078+00:00"
---

# animated-asset-skill

## 出来ること

- 四足動物と人型のボクセルキャラクターを生成し、リグ・名前付きアニメーションクリップを付けてglTF/GLBに出力する。四足動物向けは14ボーンと13クリップ、人型向けは17ボーンと33クリップをREADMEが説明している。既存のGLBまたはVOXから処理を始める方法も記載。

## 目的・背景

- 作者のボクセルゲーム向けに作られたClaude Code用スキル2種と関連ツール。READMEによると、ボクセルグリッドから体の構造と骨格を導出し、四足動物には共通の歩行アニメーション名、人型にはKayKit由来クリップのリターゲットを使う。

## 依存関係

- README記載の要件はBlender 5.2 LTS、CMake、C++17コンパイラ、Python 3.10以降、fal APIキー。人型アニメーション用にKayKit AdventurersのCC0素材を同梱すると記載。Mixamo FBXはソースとして利用可能だが同梱・再配布されない。

## 実行条件

- BlenderをPATHに置くかBLENDER環境変数で指定し、requirements.txtをインストールしてC++ボクセライザーをビルドする。画像から生成する場合はfal APIキーが必要。READMEには、鳥・ヘビ・ケンタウロス、動く尾や翼は専用ビルドスクリプトが必要、非常に短い脚ではギャロップの空中判定に失敗する場合がある、尾や臀部の高さで向き判定が反転する場合がある等の制約がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得して依存関係をインストールし、tools/voxelizerをCMakeでビルド、FAL_KEYを設定する。四足動物はconcept.pyでコンセプト画像を生成して1案を選び、run_creature.pyに選択画像URLを渡す。人型はconcept.py --kind humanoidで案を作成し、run_character.pyに選択画像URLを渡す。既存素材の場合は--glbまたは--voxで開始できる。作成済みスキルはプロジェクトまたはユーザーの.claude/skills/へコピーする手順もREADMEに記載。

## 変更履歴

- 2026-12-26: 初回登録
