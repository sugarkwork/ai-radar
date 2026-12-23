---
name: "Beastloom"
genre: "3d-motion"
url: "https://github.com/ostro-bike/Beastloom"
repo: "ostro-bike/Beastloom"
stars: 7
forks: 1
open_issues: 0
size_kb: 272
language: "HTML"
created: "2026-12-17"
updated: "2026-12-17"
archived: false
license: "MIT"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
flags: []
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/dextune/status/2133864861520351732"]
fetched_at: "2026-12-23T22:48:03.046722+00:00"
---

# Beastloom

## 出来ること

- 静的な3Dモデルに骨格を配置し、動作を編集してスキニング済みGLBを出力できる。四足・翼付き・蛇型・ルートのみのテンプレート、関節の追加、キーフレーム編集、色・法線マップの生成に対応。READMEによると、頂点ごとに最大4関節の距離ウェイトを混合する。IK、接触ソルバー、ウェイトペイントは未実装。

## 目的・背景

- クリーチャーの骨格作成から動作編集までを単体HTMLで行うためのツール。付属のEmberwingドラゴンで試せる。READMEではアカウントやサーバーは不要で、ファイルはローカルに留まると説明している。

## 依存関係

- Three.jsを使用。配布HTMLにはライセンス通知を同梱。開発時はNode.js 20以上とnpmを使用する。

## 実行条件

- WebGL 2対応のデスクトップブラウザでBeastloom.htmlを開く。入力は未圧縮・画像埋め込みの自己完結GLB、または形状のみのOBJ。静的なY-upモデル向け。読み込み時にサイズを正規化し、既存の骨格・アニメーション・モーフを破棄する。各メッシュの最初のマテリアルのみ使用。GLB書き出しは1クリップ。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 画面上部の言語ボタンで日本語と英語を切り替え可能とREADMEに記載。（出典: https://github.com/ostro-bike/Beastloom）

## 最短手順

- 1. Beastloom.htmlを取得してブラウザで開く。
2. 付属モデルで「モーション」から羽ばたきなどを選ぶ。
3. Headを選択し、フレーム0にキーを追加。60でZを20°、120で0°に戻して再生する。
4. 自作モデルの場合はGLBまたはOBJをドロップし、「側面」で頭を右に向け、骨格テンプレートを適用する。向きの補正や骨格の置き換えはキーを初期化するため、先に保存する。
5. 必要なら親関節を選び「子ボーン」から追加し、XYZで位置を調整する。
6. 再編集用に.beastを保存し、利用先向けに選択中の動作をGLBとして書き出す。

## 変更履歴

- 2026-12-23: 初回登録
