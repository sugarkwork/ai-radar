---
name: "splat-people"
genre: "3d-motion"
url: "https://github.com/Vochsel/splat-people"
repo: "Vochsel/splat-people"
license: "MIT"
stars: 35
language: "Python"
created: "2026-12-07"
updated: "2026-12-13"
forks: 5
open_issues: 0
commits_30d: 24
commit_cadence: "daily"
commits_90d: 24
size_kb: 645
archived: false
flags: ["unverified"]
risk_notes: "手順、所要時間、費用、品質に関する記述はREADMEの説明に基づく。独立した実機検証や再現性確認は未実施。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/nagi_aiwatch/status/2131384252642333011"]
fetched_at: "2026-12-27T16:50:12.718999+00:00"
---

# splat-people

## 出来ること

- 人物画像または自分で用意した全身写真から、人物を周回する動画とカメラ情報を生成し、3D Gaussian Splat（PLY）を作成・表示する手順がREADMEに記載されている。全身用と顔のクローズアップ用の結果を統合する方法、完成したsplatへの20ボーンのリグ付与、ターンテーブル動画の出力手順も紹介されている。

## 目的・背景

- READMEによると、同一人物の複数視点画像を用意する必要がある一方、動画生成ではフレームごとに人物がわずかに変わるため、各フレームの一致度がsplatの鮮明さに影響する。全身の周回に加えて顔のクローズアップ周回を作り、首付近で統合する方法と、腕などを分割した周回で生じた姿勢のずれを避ける理由が説明されている。これらは作者による説明で、独立検証は未実施。

## 依存関係

- README記載のセットアップ要件はuv、Modalアカウント、viewer用のpnpm。画像生成を利用する場合はVercel AI GatewayまたはfalのAPIキーを設定でき、自分の写真を使う場合はどちらも不要とされている。Wan 2.1 I2V 14BとLoRAをModal volumeへ取得する手順も記載。

## 実行条件

- READMEの主経路ではHumanOrbitを720pでModal A100上で実行し、splat学習・統合はModal L40S上で実行する。作者はモデル読み込み後の周回生成を約2.5分、splat処理を約6分と記載し、GPU費用は人物1人あたり1〜2ドル程度と説明している。これらはREADME上の目安であり、独立した計測値ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `uv sync` を実行し、`.env.example` を `.env` にコピーする。画像生成を使う場合は `AI_GATEWAY_API_KEY` または `FAL_KEY` を設定する。
2. `uv run modal setup` でModalを設定し、`uv run modal run pipeline/modal_orbit.py::fetch_models` を一度実行してモデルを取得する。
3. `cd viewer && pnpm install && cd ..` でviewerの依存関係を導入する。
4. `uv run pipeline/make.py theo "photo of a 34 year old man, short curly black hair, olive chore jacket, dark jeans" --images-only` で入力画像を作成し、`out/theo/front.png` を確認する。
5. `uv run pipeline/make.py theo` で処理を開始し、`uv run pipeline/sync.py theo --watch` で進捗・結果を同期する。
6. `cd viewer && pnpm dev` でviewerを起動する。
READMEに掲載されたコマンドと手順。所要時間・出力品質・環境ごとの再現性は独立確認していない。

## 変更履歴

- 2026-12-27: 初回登録
