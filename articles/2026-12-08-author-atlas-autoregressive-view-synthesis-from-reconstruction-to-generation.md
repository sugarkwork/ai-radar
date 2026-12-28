---
name: "Atlas: Autoregressive View Synthesis from Reconstruction to Generation"
genre: "article"
url: "https://worldlabs.ai/blog/atlas-paper"
published: "2026-12-08"
flags: ["unverified"]
risk_notes: "ベンチマーク結果と性能に関する記述はWorld Labsによる報告で、独立した再現確認はしていない。コードとモデル重みは2027年初頭に公開予定と記事に記載されており、現時点の公開状況はこの記事だけでは確認できない。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/ai_hakase_/status/2130770481930232009"]
fetched_at: "2026-12-28T08:00:18.189934+00:00"
---

# Atlas: Autoregressive View Synthesis from Reconstruction to Generation

## テーマ

- Atlasによる3D世界の再構成と生成を、視点画像の合成という枠組みで扱う技術記事。

## 著者の主張

- World LabsはAtlasを、テキスト・画像・深度マップ・時刻情報を扱い、過去の観測または生成フレームを条件に次のフレームを生成する自己回帰型拡散モデルと説明している。記事では、画像・動画を使った学習、カメラ情報の符号化、視点列の扱いを紹介し、再構成・生成ベンチマークの結果を報告している。

## 裏取り・注意点

- 記事本文は設計と評価の説明を含む一次資料。ベンチマーク数値や性能比較は著者側の報告として読むこと。記事が挙げる制約には、長い生成列での自己回帰ドリフト、高フレームレート動画のちらつき、カメラ姿勢を入力として受け取る一方で予測しない点がある。記事によればコードとモデル重みは2027年初頭に公開予定。動作・再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- World Labs公式記事「Atlas: Autoregressive View Synthesis from Reconstruction to Generation」

## 変更履歴

- 2026-12-28: 初回登録
