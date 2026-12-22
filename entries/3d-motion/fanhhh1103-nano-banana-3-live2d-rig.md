---
name: "Nano Banana 3 × WebGL2 Live2D Rig Viewer"
genre: "3d-motion"
url: "https://github.com/fanhhh1103/nano-banana-3-live2d-rig"
repo: "fanhhh1103/nano-banana-3-live2d-rig"
license: "MIT"
language: "JavaScript"
created: "2026-12-09"
updated: "2026-12-15"
forks: 14
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 4724
archived: false
stars: 123
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/dextune/status/2135103009566912939"]
fetched_at: "2026-12-22T08:49:23.178570+00:00"
---

# Nano Banana 3 × WebGL2 Live2D Rig Viewer

## 出来ること

- READMEによると、25個の透明RGBAパーツを使うWebGL2の変形メッシュビューアで、2.5Dの顔向き表現、視線追跡、レイヤー分離表示、表情7種、モーション6種を備える。髪、耳、尾などにスプリング物理を適用すると説明されている。これらはREADME上の機能説明。

## 目的・背景

- READMEは、Nano Banana 3（Google Flow）とAntigravityを使ってキャラクター素材を作成し、Live2D風のビューアと25パーツの抽出パイプラインを構築したプロジェクトと説明している。キャラクターはDeepSeekのクジラメイド（大肥鱼）として紹介されている。

## 依存関係

- READMEでは、ビューアは外部JavaScriptフレームワークなしで動作し、ビルド手順やnpm installは不要とされている。アセット抽出スクリプト `scripts/build_rig_assets.py` はPILとNumPyを使用すると記載。

## 実行条件

- READMEのQuick Startでは、リポジトリのルートを静的HTTPサーバーで配信し、WebGL2を有効にしたChrome、Safari、またはEdgeで開く手順を案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：
```bash
git clone https://github.com/fanhhh1103/nano-banana-3-live2d-rig.git
cd nano-banana-3-live2d-rig
python3 -m http.server 8000
```
次に、WebGL2を有効にしたChrome、Safari、またはEdgeでローカルサーバーを開く。素材抽出を行う場合は、READMEの制作工程に従い `raw_flow/*.png` を `scripts/build_rig_assets.py` に渡す。

## 変更履歴

- 2026-12-22: 初回登録
