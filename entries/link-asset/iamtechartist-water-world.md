---
name: "Water World (three.js)"
genre: "link-asset"
url: "https://github.com/iamtechartist/water-world"
repo: "iamtechartist/water-world"
license: "MIT"
stars: 70
language: "JavaScript"
created: "2026-12-09"
updated: "2026-12-09"
forks: 13
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 6484
archived: false
flags: ["unverified"]
risk_notes: "再構築・ベイク手順はREADMEの記載に基づく。独立した実行確認はしていないため、実用性・再現性は未確認。READMEはApple M4で約2分と述べているが、別環境での所要時間は不明。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2131214892891840744"]
fetched_at: "2026-12-27T21:24:05.097177+00:00"
---

# Water World (three.js)

## 出来ること

- 石造りの建物、橋、岩場、滝などを配置したラグーンの3Dシーンをブラウザで見学できる。自動ツアーと手動カメラ操作に対応し、音声のオン・オフも可能。READMEでは、水面の波による屈折、砂底の模様やコースティクス、滝や環境音の生成について説明している。

## 目的・背景

- READMEによると、シーンの建物・橋・岩はコードから作成され、`src/layout.json`で配置を定義してページとBlenderの両方で読み込む。

## 依存関係

- README記載の実行時構成はthree.js 0.187とVite。モデル再構築ではBlender 5.3、追加パッケージとして`@gltf-transform/core`、`@gltf-transform/extensions`、`@gltf-transform/functions`、`meshoptimizer`を使う。WebP変換にはffmpegが必要と記載されている。

## 実行条件

- ブラウザ版はインストール不要で、WebGL 2対応の現行ブラウザが必要とREADMEに記載。開発・ビルドにはNode.js 20.19以上が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。
素材ライセンス: Water Worldのコード・3Dモデル・サウンドにMIT License（2026年著作権表示）が適用されるとREADMEに記載。Techartistの名称・ロゴは対象外。fetched_at: 2026-12-28（出典: https://github.com/iamtechartist/water-world/blob/main/README.md）
商用利用: README上、対象のコード・3Dモデル・サウンドは個人・商用作品で利用可能。素材コピーの配布時はライセンスファイルを添付。作品利用の許可と素材自体の再配布条件を区別すると、MIT本文はコピーの配布・販売を許可し、著作権表示と許諾文の収録を条件とする。Techartistの名称・ロゴはライセンス対象外。fetched_at: 2026-12-28（出典: https://github.com/iamtechartist/water-world/blob/main/LICENSE）
クレジット表記: MIT対象物のコピーまたは実質的部分には、著作権表示と許諾文を含める必要あり。READMEは配布コピーにLICENSEファイルを添付するよう案内。公開作品への別途クレジット掲載が必要とは確認できない。fetched_at: 2026-12-28（出典: https://github.com/iamtechartist/water-world/blob/main/LICENSE）
対応ファイル形式: READMEが明記するコード・配布物の形式はJavaScript（.js）、JSON（.json）、Pythonスクリプト（.py）、GLB（.glb）、テクスチャ（.png、生成後は.webp）。README記載のBlender 5.3は生成環境であり、.blend形式の配布は確認できない。fetched_at: 2026-12-28（出典: https://github.com/iamtechartist/water-world/blob/main/README.md）

## 最短手順

- ブラウザ版はREADMEのライブページを開いてEnterを押す。モデル再構築は、Blender 5.3で `blender -b --factory-startup --python art/build.py -- --bake --size 4096 --samples 256` を実行し、続けてREADME記載のnpmパッケージをインストールして `node tools/pack.mjs` を実行する。READMEには、簡易ベイク設定として`--size 2048 --samples 48`も掲載されている。

## 変更履歴

- 2026-12-27: 初回登録
