---
name: "three-painterly"
genre: "3d-motion"
url: "https://github.com/minchenlee/three-painterly"
repo: "minchenlee/three-painterly"
license: "MIT"
stars: 9
language: "JavaScript"
created: "2026-11-05"
updated: "2026-11-13"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 78
size_kb: 1470
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/AKhomssi/status/2138241439125717086"]
fetched_at: "2027-01-01T03:02:06.228791+00:00"
---

# three-painterly

## 出来ること

- READMEによると、PainterlyPassはthree.jsシーンを印象派風の筆致で描画するポストプロセスパス。深度からワールド位置を再構成し、面に沿って筆致を配置する。RenderPassの代わりに使い、後段にOutputPassを追加しないよう案内されている。BakedDebrisは衝突をブラウザー内で事前計算し、時間を指定して破片の状態を再生する仕組み。setTime(t)で時間を前後に移動できる。

## 目的・背景

- READMEでは、両モジュールをボクセル街角作品から切り出した小規模なthree.jsモジュールと説明している。PainterlyPassはメッシュに手を加えず、深度バッファを使うポストプロセスとして筆致を配置する方式として紹介されている。

## 依存関係

- README記載の導入コマンドは `npm i painterly-pass baked-debris three`。両モジュールにはthree.js r160以降（WebGL 2）が必要。ビルド手順は不要と記載されている。

## 実行条件

- READMEでは、リポジトリのルートをHTTPで配信して各exampleを開く手順を案内している。例として `python3 -m http.server` または `npx serve .` を記載。Voxel Parisの例はthree.jsをCDNから読み込み、初回にブラウザーで街を生成する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、PainterlyPassを `composer.addPass(new PainterlyPass(scene, camera, { strokeSize: 7 }))` で追加する。BakedDebrisは `new BakedDebris({ pieces, bursts, solid, ground: 0 })` を作成して `scene.add(boom.mesh)` し、`boom.setTime(seconds)` で時間を指定する。オプションや制約の詳細は各パッケージREADMEを参照。

## 変更履歴

- 2027-01-01: 初回登録
