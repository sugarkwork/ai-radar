---
name: "Image2World"
genre: "3d-motion"
url: "https://github.com/TingdeLiu/Image2world"
flags: ["unverified"]
risk_notes: "READMEによると生成形状は実機ロボットの安全な移動を保証しない。Marble APIは2027年1月8日終了予定と記載されている。Atlasは別のプロジェクトキーと有料送信が必要。"
repo: "TingdeLiu/Image2world"
stars: 17
forks: 3
open_issues: 0
size_kb: 95012
language: "Python"
created: "2026-06-28"
updated: "2026-12-20"
archived: false
license: "MIT"
commits_30d: 8
commits_90d: 18
commit_cadence: "weekly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/cutetoxicguy/status/2135420112937029736"]
fetched_at: "2026-12-23T07:36:42.820245+00:00"
---

# Image2World

## 出来ること

- Gaussian splatによる表示、衝突メッシュ、占有マップを使った3Dシーンの閲覧と経路計画。作者の報告ではデモの既知障害物を考慮した経路は5.27 m。未知セルにも余裕を設けると最遠の残存目標に到達できない。

## 目的・背景

- 写真から構築した空間の見た目と移動可能領域を比較する。ローカルSHARPは元画像付近の可視面を再構成し、動画にはCOLMAPとNerfstudio Splatfactoを使用する。

## 依存関係

- デモはNode.js 24、npm、WebGL対応ブラウザー。保存済みマップのA*計算にはPython、NumPy、Pillowを使用。ローカル写真生成ではSHARPのセットアップが必要。

## 実行条件

- デモ閲覧にはPython、モデル重み、CUDA GPU、APIキーは不要。ローカル生成では初回に数GBの重みを取得する場合があり、CUDA GPUを推奨。動画学習スクリプトはWindowsと別のWSL Nerfstudio環境を使用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `git clone https://github.com/TingdeLiu/Image2world.git` → `cd Image2world` → `npm ci` → `npm run doctor` → `npm run demo`。ブラウザーでDemo Officeを開き、WASDとマウスで移動・視点操作。FPSで衝突を、Flyで形状を確認する。

## 変更履歴

- 2026-12-23: 初回登録
