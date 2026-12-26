---
name: "ForeSeek: Foresight-Driven Reasoning for Long-Form Video Understanding"
genre: "article"
url: "https://arxiv.org/abs/2611.26024"
published: "2026-11-19"
flags: ["unverified"]
risk_notes: "unverified。精度と観察フレーム数の比較（5ベンチマーク、最強の検索型エージェント比で2.5〜4.4倍少ないフレーム）は著者らの報告であり、独立実測ではない。実用環境での再現性は未確認。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2124276679925481513"]
fetched_at: "2026-12-26T16:50:43.836981+00:00"
---

# ForeSeek: Foresight-Driven Reasoning for Long-Form Video Understanding

## テーマ

- 長尺動画の内容について質問に答える際の、視覚言語モデルを使った前向き探索型エージェント ForeSeek。

## 著者の主張

- 著者らは、5つの長尺動画ベンチマークで、最も強い検索型比較手法と同等以上の精度を保ちながら、観察フレーム数を2.5〜4.4分の1にしたと報告している。これは論文中の実験報告であり、独立した再測定ではない。

## 裏取り・注意点

- 論文では、動画全体を疎に走査し、質問とフレームから最初の区間信念・期待を作成。その後、対象区間のフレームで期待を検証し、確認なら回答、部分確認なら狭い区間へ絞り込み、見つからなければその区間の優先度を下げて別区間へ進む手順を説明している。公式READMEには8B重み・学習データ・評価実装の案内があり、評価にはローカルvLLMまたはOpenAI互換エンドポイント、学習にはRayクラスタ、フレーム抽出にはffmpegが記載されている。論文の効果主張や再現性は独立確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文（arXiv, 2026-11-19）: https://arxiv.org/abs/2611.26024
著者らの公式コード・README: https://github.com/harry0021/ForeSeek

## 変更履歴

- 2026-12-26: 初回登録
