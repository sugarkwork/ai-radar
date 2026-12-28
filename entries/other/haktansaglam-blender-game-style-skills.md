---
name: "Blender Game Style Skills"
genre: "other"
url: "https://github.com/HaktanSaglam/blender-game-style-skills"
repo: "HaktanSaglam/blender-game-style-skills"
license: "MIT"
stars: 2
language: "Python"
created: "2026-12-08"
updated: "2026-12-09"
forks: 0
open_issues: 0
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 6
size_kb: 22259
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/CY160909/status/2130884331690221993"]
fetched_at: "2026-12-28T04:45:10.760165+00:00"
---

# Blender Game Style Skills

## 出来ること

- 同じ3Dモデルを、toon、halftone、one-bit、sketch、mono accent、clay、plush、knit、paper、cardboard、low-poly、voxel、PS1、hologramの14スタイルでレンダリングするスキル集。READMEではスタイルごとに見た目の特徴と参考ゲームを説明している。スタイル変更ではコピーを使い、材質・照明・ポストエフェクトを調整し、voxel、clay、plushではコピーのメッシュも再構築すると記載。

## 目的・背景

- ゲーム開発初期に、全アセットを作り込む前に主役や代表的なシーンで見た目を比較し、ゲームのアートスタイルを検討する用途をREADMEが提示している。README記載のギャラリー例は著者による提示で、独立した再現確認はしていない。

## 依存関係

- コマンドラインで実行できるBlender 4.2以降が必要（READMEでは5.2でテスト済みと記載）。エージェント連携にはClaude Code、Codex、Gemini CLI、Cursorなど、SKILL.mdを読むエージェントを利用できる。エージェントを使わず、同梱のstyles.pyをBlenderから直接実行する方法も記載されている。

## 実行条件

- README記載の例では、リポジトリ内のskills/game-style-kit/scripts/styles.pyをBlenderのバックグラウンドモードで実行し、入力GLB、出力先、スタイル、解像度を指定する。複数スタイルを指定する例と、STYLES_BGで背景色を揃える例がある。完全なオプション一覧はskills/game-style-kit/SKILL.mdを参照するよう案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従い、15個のスキルフォルダをまとめて導入する。例として、`npx skills add HaktanSaglam/blender-game-style-skills -g -a codex`でCodex向けに追加し、Blender 4.2以降をコマンドラインから使える状態にしたうえで、エージェントにモデルのtoon・voxel等でのレンダリングを依頼する。エージェントを使わない場合はREADME記載のBlenderコマンドでstyles.pyを実行する。

## 変更履歴

- 2026-12-28: 初回登録
