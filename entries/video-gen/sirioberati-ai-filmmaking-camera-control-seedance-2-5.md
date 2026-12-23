---
name: "AI filmmaking camera control with Seedance 2.5 and three.js"
genre: "video-gen"
url: "https://github.com/sirioberati/ai-filmmaking-camera-control-seedance-2-5"
flags: ["unverified"]
risk_notes: "Seedanceがカメラの動きをどの程度維持するかは作者の報告。独立した実測は未確認。生成には別途TeinのアカウントとAPIキーが必要。料金の具体額は添付READMEでは不明。"
repo: "sirioberati/ai-filmmaking-camera-control-seedance-2-5"
stars: 839
forks: 123
open_issues: 0
size_kb: 382940
language: "TypeScript"
created: "2026-11-07"
updated: "2026-11-07"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 5
commit_cadence: "monthly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/CY160909/status/2122881477969076265"]
fetched_at: "2026-12-23T10:36:06.822556+00:00"
---

# AI filmmaking camera control with Seedance 2.5 and three.js

## 出来ること

- ドリー、クレーン、オービット、FPV、長回しなど137種類のカメラワークをthree.jsのコードで編集できる。灰色の3Dセットと縞模様の人物代用モデルを使った参照動画をRemotionで生成し、人物写真とプロンプトを添えてSeedance 2.5に渡す構成。READMEには作者による生成例と比較例へのリンクがある。

## 目的・背景

- カメラの位置や動き、タイミングをコードで指定し、映像の人物や背景の生成をモデルに任せる手法。人物を縞模様のカプセルなどで表現し、参照映像の人物外観が生成結果に引き継がれるのを避ける狙い。作者は動画参照と絵コンテ参照の比較も紹介している。

## 依存関係

- three.js、Remotion、Node.js 22.12以降、ffmpeg。初回レンダリング時にRemotionがヘッドレスChromeを取得する。Seedance 2.5による生成にはTein MCPまたはAPIを利用する。

## 実行条件

- 初回セットアップにネットワーク接続が必要。生成には本人のTeinアカウントとAPIキーが必要で、リポジトリはキーを保存しないとREADMEに記載されている。OS対応範囲は添付READMEでは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリ内で `cd engine/cinematic && npm install` を実行する。
2. `tools/render-pill.sh CAM06-Orbit` で参照動画をレンダリングする。READMEでは7秒、24fps、1280×534と説明されている。
3. `templates/CAM06-Orbit/` の `template.ts`、`prompts/`、`sent.json` を確認する。
4. Teinのキーを取得し、READMEが案内する `docs/tein-endpoint.md` に従って参照動画を `reference_video`、写真を `reference_image` としてドラフト生成に渡す。
5. 参照動画とドラフトを比較してから最終生成する。

## 変更履歴

- 2026-12-23: 初回登録
