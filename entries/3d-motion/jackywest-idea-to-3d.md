---
name: "Idea to 3D"
genre: "3d-motion"
url: "https://github.com/jackywest/idea-to-3d"
repo: "jackywest/idea-to-3d"
stars: 3
forks: 3
open_issues: 0
size_kb: 41818
language: "JavaScript"
created: "2026-10-20"
updated: "2026-10-20"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 3
commit_cadence: "monthly"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2133457175473238450"]
fetched_at: "2026-12-25T06:02:13.077895+00:00"
---

# Idea to 3D

## 出来ること

- 物語の指示からThree.jsの短いアニメーションシーンを構成するClaude Code用スキル。キャラクターの移動、物体の受け渡し、カメラの追従などを設定し、src/scene.jsで世界・タイムライン・ショットを編集できる。ASCII地図から街路を構成でき、独自のGLBも利用できる。ブラウザーではCキーで自由な周回視点に切り替え、スペースキーで一時停止できる。READMEによると、監査は画角、遮蔽、壁への侵入、身体の貫通、動きなどを検査し、コンタクトシートとMP4プレビューを生成する。映像の美しさや物語の明瞭さは目視確認が必要。物理エンジン、リップシンク、完成動画の書き出しはない。

## 目的・背景

- Jacky Westが制作した、物語から編集可能な3Dシーンを作るためのツール。READMEではv0.2で演出用Director、CC0素材、映像監査を追加し、時刻の純粋関数としてシーンを描画すると説明している。コードはMIT、同梱モデルはCC0 1.0。第三者素材にはそれぞれのライセンスが適用される。

## 依存関係

- Node.js 18以上が必要。指示からシーンを作る際はClaude Codeを使用する。視覚的なQAにはシーンフォルダーへのpuppeteer-core導入とChromeまたはChromiumが必要。ブラウザーでのローカル実行にはThree.jsプロジェクトのテンプレートを利用する。

## 実行条件

- READMEによると生成済みシーンはローカルブラウザーで動作し、実行時のネットワーク、アカウント、APIキーを必要としない。Claude Codeの利用条件は別途適用される。視覚QA用ブラウザーがない場合、スキルはlintのみ実施する。低ポリゴンのカートゥーン調で、同梱素材は33モデル、3.7 MB。衝突は経路や境界ボックスで回避する設計。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- git clone https://github.com/jackywest/idea-to-3d.git
node idea-to-3d/skills/idea-to-3d/scripts/install.mjs

Claude Codeで「Use idea-to-3d: a robot delivers a parcel to a woman at her door, trips on a cone, the parcel flies, she reacts.」と指示する。生成されたシーンのフォルダーで node serve.mjs を実行する。既存デモを使う場合はリポジトリ直下で node skills/idea-to-3d/scripts/scaffold.mjs /tmp/demo --scene examples/b-robot-mishap/scene.js を実行し、生成先で node serve.mjs を実行する。/tmp/demoはREADMEの例であり、環境に応じて新規フォルダーのパスを指定する。

## 変更履歴

- 2026-12-25: 初回登録
