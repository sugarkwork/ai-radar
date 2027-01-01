---
name: "Scene Lab"
genre: "3d-motion"
url: "https://github.com/itsdways/astra-scene-lab"
repo: "itsdways/astra-scene-lab"
license: "MIT"
language: "JavaScript"
created: "2026-12-30"
updated: "2026-12-30"
forks: 0
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 345
archived: false
stars: 0
flags: []
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
risk_notes: ""
sources: ["https://x.com/BeyondTheBoxCN/status/2138432449374035990"]
fetched_at: "2027-01-01T21:53:57.094467+00:00"
---

# Scene Lab

## 出来ること

- 編集可能な3D関節キャラクターを作成し、idle・walk-in-place・waveのポーズをブレンドできる。高さ、肩幅、四肢の長さ、アクセント色を調整可能。GLSLの水風・エッチング金属・地層風パターン、色やサイズを設定できる12種類のSVGアイコンも含む。JSON設定のダウンロードとSVG出力に対応する。READMEは、スキンメッシュ、ヒューマノイドのリターゲット、IK、足接地、移動制御、GLB出力を含まないと説明している。

## 目的・背景

- コーディングエージェントが作成したキャラクターの動き、動作中に変化するマテリアル、統一感のあるUIアイコンを、小規模で編集可能なブラウザー向けコンポーネントとして扱うためのコミュニティプロジェクト。READMEによれば、AAA向けアートパックではなく、学習・適応用の小さな部品集。

## 依存関係

- ランタイム依存はThree.jsのみ。ViteとPlaywright Coreは開発依存。READMEは、外部画像・フォント・アニメーション・音楽・効果音素材を実行時にダウンロードしないとしている。

## 実行条件

- Node.js 22.12以降とWebGL 2対応のモダンブラウザーが必要。READMEの手順はnpm ci、npm run devを実行し、Viteが表示するlocalhostを開く。ブラウザーテストにはChromium系実行ファイルが必要で、CHROME_PATHを指定できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- npm ciを実行し、npm run devで起動して表示されたlocalhostを開く。既存のThree.jsシーンで使う場合は、src/rig.jsからcreateCharacter、motionPose、blendPosesを読み込み、キャラクターのrootをsceneに追加し、レンダーループでポーズを適用する。マテリアル例ではsrc/swatches.jsのcreateSwatchを使い、毎フレーム秒単位の経過時間でsetTimeを呼ぶ。

## 変更履歴

- 2027-01-01: 初回登録
