---
name: "OpenPixel-RPG"
genre: "image-gen"
url: "https://github.com/tensor2023/OpenPixel-RPG"
repo: "tensor2023/OpenPixel-RPG"
license: "unknown"
stars: 271
language: "TypeScript"
created: "2026-05-21"
updated: "2026-06-15"
forks: 24
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 197880
archived: false
flags: ["unverified"]
risk_notes: "READMEはAlphaと記載しています。READMEのライセンスバッジはGeoPixel/LICENSEを指しており、リポジトリ全体への適用範囲は確認できません。APIキーや外部サービスの利用条件・費用はREADMEだけでは確認できません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/dextune/status/2125854571071160822"]
fetched_at: "2026-12-30T14:28:40.900542+00:00"
---

# OpenPixel-RPG

## 出来ること

- READMEによると、写真のアップロードまたは地名・住所の入力から、ピクセルアート地図とNPCを含むインタラクティブなJRPGワールドを生成します。モードは写真入力、NYCランドマーク探索、世界各地の住所入力の3種類です。NPCはオーケストレーターがローカル知識・性格・バックストーリーを設計し、スプライトを生成すると説明されています。これらはREADME記載の機能説明であり、独立した動作検証はありません。

## 目的・背景

- READMEでは、NYC固有のデータパイプラインを世界各地で使えるOSM Overpass・衛星画像・Google 3D Tilesに置き換え、WorldXのAIワールドエンジンを統合したプロジェクトと説明しています。

## 依存関係

- README記載: Node.js 18以降、TypeScript 5系、React 19。フロントエンド依存関係はnpm、Python依存関係はrequirements.txtから導入します。Google Maps、Gemini、DashScopeのAPIキーを設定する手順があります。モード3には別のバックエンドも起動します。

## 実行条件

- README記載の起動手順では、G_gen_pixelディレクトリでnpm installとpip install -r requirements.txtを実行し、.env.exampleから.envを作成してAPIキーを設定します。Viteフロントエンド（5173）、メインバックエンド（5001）、モード3用バックエンド（5002）をそれぞれ起動します。README上の手順であり、実行確認はありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの写真入力モード: 画像を選び、Pixel Styleのプロンプトを設定してGenerate Pixel Mapを実行。地図の読み込み後にGenerate GeoPixel Gameを選び、Enter Worldで開始します。住所入力モード: 住所を入力してLoad Map、範囲とスタイルを調整しGenerate Global Map、続いてGenerate WorldX Gameを実行してEnter Worldを選びます。

## 変更履歴

- 2026-12-30: 初回登録
