---
name: "Voxel Chibi Character Skill"
genre: "coding-agent"
url: "https://github.com/Douglath/voxel-chibi-character"
repo: "Douglath/voxel-chibi-character"
license: "Apache-2.0"
stars: 51
language: "JavaScript"
created: "2026-09-20"
updated: "2026-11-25"
forks: 7
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 4
size_kb: 39361
archived: false
flags: ["unverified"]
risk_notes: "READMEでは、Apache-2.0の許諾対象からキャラクターデザイン、公式素材、派生モデル・画像・スクリーンショット等を除外している。生成物の権利は別途確認が必要。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2131871722291032090"]
fetched_at: "2026-12-27T07:38:09.751725+00:00"
---

# Voxel Chibi Character Skill

## 出来ること

- 画像からQ版キャラクターの四視図を作る技能、四視図をもとに体素風キャラクターを制作する技能、両工程をつなぐ入口を含む。READMEによると、建模技能は静的GLBと三視図を出す快速预览、または绑定・動態を含む成品制作に対応する。薄片、開孔枠、帯、紐、開口シェルなどの配件構成例も案内されている。

## 目的・背景

- コーディング助手がルール、母版、スキャフォールドを使ってキャラクター制作を進めるための技能集。READMEは自動識図建模サービスではなく、新しいキャラクターごとに参考画像に合わせた造形調整、绑定、验收が必要と説明している。

## 依存関係

- 建模にはNode.jsが必要。オフラインHTMLのパッケージ作成にはPythonが必要で、Three.js 0.180.0はパッケージに同梱される。画像ツールまたはNode.js/Pythonの実行能力など、選択する工程に応じた環境も必要。

## 実行条件

- Codexなどskill対応環境に技能ディレクトリを配置し、参考画像と必要な設計引き継ぎ資料を指定して利用する。READMEの手順はReleasesからZIPを取得・展開し、頂層の技能ディレクトリをskillsディレクトリへコピーするもの。通常のキャラクター制作で回帰検査を実行する必要はないと記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Releasesから使う技能ZIPを取得して展開する。2. 技能ディレクトリをskillsディレクトリへコピーする。3. 参考画像を用意し、対応する技能名と希望する制作モードを助手に指示する。READMEの例は「用 voxel-chibi-character，快速预览模式，根据这张参考图建模」。

## 変更履歴

- 2026-12-27: 初回登録
