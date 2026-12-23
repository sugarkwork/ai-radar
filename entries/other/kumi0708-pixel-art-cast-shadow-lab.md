---
name: "Pixel Art Cast Shadow Lab"
genre: "other"
url: "https://github.com/kumi0708/pixel-art-cast-shadow-lab"
repo: "kumi0708/pixel-art-cast-shadow-lab"
stars: 1
forks: 0
open_issues: 0
size_kb: 574
language: "JavaScript"
created: "2026-12-14"
updated: "2026-12-14"
archived: false
license: "MIT"
commits_30d: 2
commits_90d: 2
commit_cadence: "monthly"
flags: []
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/dextune/status/2134015850046709902"]
fetched_at: "2026-12-23T08:10:34.852460+00:00"
---

# Pixel Art Cast Shadow Lab

## 出来ること

- 作者の説明によれば、スプライトの現フレームをせん断・圧縮して地面に投影し、歩行やスライムの変形に影を追従させる。時刻、影色、合成方法、解像度を切り替え、乗算と黒の半透明重ね合わせなどを比較できる。

## 目的・背景

- SpriteCookのGodot・Unity向け解説を参考に、Canvas 2Dと素のJavaScriptで再実装したもの。接地線を変換原点とし、アルファから作った単色シルエットを地面に乗算する。影をスプライトより先に描くことでキャラクターや建物を暗くしない設計。街灯による点光源の影は作者独自の拡張。

## 依存関係

- 外部依存パッケージとビルド手順は不要。画像素材もコードで生成する。ローカル配信には任意の静的サーバーを使用する。

## 実行条件

- ES ModulesとCanvas 2Dを利用できるブラウザが必要。file://では開けない。READMEはスマートフォンでのタップ操作にも対応すると説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリのルートで `python3 -m http.server 8000` を実行し、ブラウザで `http://localhost:8000` を開く。WASD・矢印キー・クリックで移動し、右パネルで時刻や合成方法を変更する。

## 変更履歴

- 2026-12-23: 初回登録
