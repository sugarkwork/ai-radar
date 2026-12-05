---
name: "Tree-Ising: Repairing Language Models with Bit-Level Ising Edits"
genre: "article"
url: "https://arxiv.org/abs/2611.14210"
published: "2026-11-10"
flags: ["unverified"]
risk_notes: "効果・精度・所要時間・費用は論文著者の報告であり、この確認では独立に再現していません。投稿の「31分・0.90ドル」は本文で確認できた範囲では約0.90ドルの記述と一致しますが、31分は確認できませんでした。投稿のQwen3.5-2B GSM8K 21.6%→69.4%は論文要旨に記載があります。"
type: "article"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/ai_hakase_/status/2120777119995215915"]
fetched_at: "2026-12-05T22:21:21.088485+00:00"
---

# Tree-Ising: Repairing Language Models with Bit-Level Ising Edits

## テーマ

- LLMの推論ループに対して、モデル重みを直接編集するTree-Ising手法を提案する研究論文。論文は、編集可能なBF16重みを状態木として表し、フォワードパス統計からループを弱めて結論方向を強める目的関数を作り、出力行ごとの独立したQUBO（Ising）問題として解く方法を説明しています。

## 著者の主張

- 著者らはQwen3.5-0.8Bの実験で、Tree-Ising SAがMATH-500で54.6%、比較対象のエージェント編集が51.7%、ベースモデルが7.9%だったと報告しています。Qwen3.5-2Bでは、ベースモデルのみで層と編集量を選び、greedy GSM8K精度が21.6%から69.4%に上がったと要旨に記載しています。これらは論文著者の実験報告です。

## 裏取り・注意点

- 手法の説明、実験設定、結果は論文本文に記載されています。関連する著者リポジトリのREADMEにはPython 3.11、LinuxとNVIDIA CUDA GPUを用いた再現手順が掲載され、A100 40 GBを実験環境として報告しています。ただし論文記事の主張を独立に再現したものではありません。投稿にあるQwen3.5-0.8BのMATH-500 54.6%は論文要旨と一致します。投稿にある31分は確認できた論文記載では確認できず、費用約0.90ドルは記載があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文ページ：https://arxiv.org/abs/2611.14210
論文本文：https://arxiv.org/html/2611.14210v1
著者リポジトリREADME：https://github.com/TheQuantumGOAT/Tree-Ising

## 変更履歴

- 2026-12-05: 初回登録
