---
name: "NB3 Live2D"
genre: "other"
url: "https://github.com/ammosu/nb3-live2d"
repo: "ammosu/nb3-live2d"
stars: 15
forks: 2
open_issues: 0
size_kb: 239726
language: "TypeScript"
created: "2026-12-10"
updated: "2026-12-10"
archived: false
license: "MIT"
commits_30d: 13
commits_90d: 13
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/dextune/status/2133570415410704594"]
fetched_at: "2026-12-25T02:45:48.412846+00:00"
---

# NB3 Live2D

## 出来ること

- Nano Banana 3で生成した画像層から42層のリグを構築する。READMEによると、WebGL2で頭の回転、まばたき、表情変更、髪の動きを表示でき、Cubism SDKは不要。目や口の細部は scripts/build_rig.py が固定座標を使わずに切り分ける。

## 目的・背景

- キャラクター画像のレイヤー分割からブラウザ表示までの制作例。元の langcore-live2d-studio を改変し、リグ構築処理をPythonで実装している。制作記事、プロンプト、位置合わせの測定資料も収録されている。

## 依存関係

- 表示には studio のnpm依存関係とViteを使用。リグ再構築には uv 経由で numpy、pillow、scipy を使用する手順が示されている。素材生成にはGoogle AI StudioのNano Banana 3を使用したと作者が説明している。

## 実行条件

- ブラウザ表示はWebGL2エンジンを使用する。READMEにはOSやNode.js・Pythonの必要バージョンの明記がない。収録済み素材からリグを再構築する手順がある。コードはMIT、改変元のstudioはMIT、同梱MediaPipeはApache-2.0とREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリ内で `cd studio && npm install && npm run build && npx vite preview --port 8795` を実行する。リグを再構築する場合はリポジトリのルートで `uv run --with numpy,pillow,scipy python -I scripts/build_rig.py raw2 studio/public/model verify.png` を実行する。

## 変更履歴

- 2026-12-25: 初回登録
