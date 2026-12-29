---
name: "WVY-3D-23m"
genre: "3d-motion"
url: "https://huggingface.co/StarpowerTechnology/WVY-3D-23m"
model: "StarpowerTechnology/WVY-3D-23m"
license: "apache-2.0"
downloads: 166
likes: 3
created: "2026-11-14"
updated: "2026-11-14"
flags: ["unverified"]
risk_notes: "対応語彙は25種類の物体と6種類のスタイルに限られ、任意のメッシュを作るモデルではないと作者が説明。作者掲載のベンチマークでは未学習の物体・スタイル組合せ240件中218件が規定チェックを通過した一方、SVGは64/80件で、チェックを通過しても形状が不完全な例がある。これらはモデルカード記載の作者評価であり、独立した再現確認ではない。"
type: "model"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/dextune/status/2130301370120958024"]
fetched_at: "2026-12-29T02:01:36.364064+00:00"
---

# WVY-3D-23m

## 出来ること

- 短いプロンプトから、three.jsでTHREE.Groupを構築するJavaScript、単体のSVG文書、または符号付き距離関数を使うGLSL ES 3.0フラグメントシェーダーを生成する。モデルカード記載のブラウザSpaceでは生成コードを実行でき、three.js出力をGLBとして書き出せる。

## 目的・背景

- Starpowerが設計した、23.1Mパラメータのテキスト生成モデル。作者によると、物体とスタイルの組合せを一部学習から除外し、既知の物体・スタイルの要素を組み合わせる能力を評価している。作者の説明では、任意のメッシュ生成ではなく、学習データの手続き的な造形表現に出力が寄る。

## 収録ファイル

- モデルカードにはmodel.safetensors、config.json、tokenizer.json、wvy3d/（モデル・トークナイザー・ローダー）、generate.py、benchmark.json、demo_manifest.json、gallery_manifest.json、media/が記載されている。重みはFP32 safetensors、約92 MBとされる。

## 実行条件

- 作者の案内ではPython環境でtorch、safetensors、huggingface_hubをインストールし、Hugging Face CLIでモデルを取得してgenerate.pyを実行する。Python APIからもロードと生成が可能。CPU速度・メモリの記載はApple M4 CPUでの作者測定値。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの例: `pip install torch safetensors huggingface_hub`、`hf download StarpowerTechnology/WVY-3D-23m --local-dir WVY-3D-23m`、`cd WVY-3D-23m` の後、`python generate.py "a pixel car"`。形式は `--format sdf` または `--format svg` で指定でき、SVGは `--out rocket.svg` のように保存先を渡せる。Pythonでは `wvy3d.load("StarpowerTechnology/WVY-3D-23m")` と `wvy3d.generate(model, tok, "a wireframe frog", "threejs", seed=0)` を使う。

## 変更履歴

- 2026-12-29: 初回登録
