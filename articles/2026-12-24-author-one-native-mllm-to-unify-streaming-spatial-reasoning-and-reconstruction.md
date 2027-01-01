---
name: "One Native MLLM to Unify Streaming Spatial Reasoning and Reconstruction"
genre: "article"
url: "https://arxiv.org/abs/2612.41456"
published: "2026-12-24"
flags: []
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
risk_notes: ""
sources: ["https://x.com/crazyMLguy/status/2137686805860512020"]
fetched_at: "2027-01-01T18:09:24.131554+00:00"
---

# One Native MLLM to Unify Streaming Spatial Reasoning and Reconstruction

## テーマ

- Uspaceは、映像ストリームに対する空間質問への応答と、シーンのオンライン3D再構成を単一のマルチモーダル言語モデルで行う手法。

## 著者の主張

- 著者らは、入力フレームごとにモデル内部状態から密な深度とカメラ姿勢を推定し、同じ状態を使って空間質問に回答すると説明している。StreamLinkで現在フレームと過去フレームの情報を結び、時間方向の対応を扱う。論文の報告ではUspace-4BはVSI-Benchで74.2、Stream3D-Benchの回答タイミング精度で96.1%、単一GPUで約33 ms/フレーム。これらは論文内の評価結果であり、独立した実測として確認したものではない。

## 裏取り・注意点

- arXiv掲載の論文要旨と著者プロジェクトページで方式と報告値を照合。プロジェクトページはベンチマーク数値が論文の表・図に基づき、ギャラリーはモデル自身の出力を再生すると説明している。実用環境での再現性や性能は本確認では検証していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文: https://arxiv.org/abs/2612.41456
著者プロジェクトページ: https://h-embodvis.github.io/Uspace/

## 変更履歴

- 2027-01-01: 初回登録
