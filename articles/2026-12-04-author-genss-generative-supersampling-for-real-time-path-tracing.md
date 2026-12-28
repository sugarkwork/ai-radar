---
name: "GenSS: Generative supersampling for real-time path tracing"
genre: "article"
url: "https://gpuopen.com/learn/genss-generative-supersampling-research/"
published: "2026-12-04"
flags: ["unverified"]
risk_notes: "AMDは研究プロトタイプの実験条件で得た結果で、製品の性能や画質を示すものではないと明記。記事では適応サンプリングが未最適化のヒューリスティックで、影に残留フリッカーがあると報告されている。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/cutetoxicguy/status/2130731707490025850"]
fetched_at: "2026-12-28T09:17:41.075736+00:00"
---

# GenSS: Generative supersampling for real-time path tracing

## テーマ

- AMDの研究手法GenSS（Generative Supersampling）を使い、リアルタイムパストレーシングの疎なレイサンプルからフレームを生成する方法。記事では、ワールド空間法線を生成の初期値にし、パストレーサー由来の照明情報で生成を導く設計を説明している。

## 著者の主張

- 記事によると、GenSSは16フレームを1 sppでウォームアップした後、画像全体の平均を0.25 sppに下げる。モーションベクトルからディスオクルージョンを、roughnessバッファから視点依存の反射領域を見つけ、選んだ画素に新しいサンプルを割り当て、他の画素では前フレームの情報を再利用する。比較した3シーンでは、記事掲載の0.25 spp条件でPSNR・SSIM・LPIPSの各指標がGenSS優位だったと報告している。

## 裏取り・注意点

- 記事自体がAMDの一次資料で、生成を法線バッファから開始する方法、ノイズの多いフレームを軽量デノイザーで粗い照明推定に変換してalbedo・roughness・depthとともに条件付けする方法、サンプリング領域の選定方法を説明している。記事はGenSSを研究結果のみと位置付け、AMD製品の一部ではないと明記する。結果と手順はAMDの説明・比較に基づくもので、独立した実機検証はしていない。適応サンプリングは未最適化のヒューリスティックで、特に影にフリッカーが残るとの記述がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- AMD GPUOpen「GenSS: Generative supersampling for real-time path tracing」— https://gpuopen.com/learn/genss-generative-supersampling-research/

## 変更履歴

- 2026-12-28: 初回登録
