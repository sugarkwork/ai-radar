---
name: "AA-InboxBenchでオープンウェイトとクローズドモデルのハードフェイルを比較した投稿"
genre: "eval"
url: "https://reddit.com/r/LocalLLaMA/comments/1yr9ulv/openweight_didnt_flop_alone_on_aainboxbench"
published: "2026-12-22"
flags: ["unverified"]
risk_notes: "投稿者が列挙した各モデルの平均点・ハードフェイル率・オープンウェイト分類は、確認した公式資料だけでは個別に照合できていない。ベンチマーク結果は15の非公開シナリオとArtificial Analysisの評価条件に基づくもので、実運用全般の性能を示すものではない。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/ai_hakase_/status/2136025854090023039"]
fetched_at: "2026-12-24T14:48:05.025365+00:00"
---

# AA-InboxBenchでオープンウェイトとクローズドモデルのハードフェイルを比較した投稿

## テーマ

- AA-InboxBenchのpass^3とハードフェイルをめぐり、オープンウェイトモデルとクローズドモデルの結果を比較する投稿。

## 著者の主張

- 投稿者はArtificial Analysisの公開結果から数値を集計し、低いpass^3やハードフェイルはオープンウェイトに限らずクローズドモデルにも見られると述べる。また、pass^3では15シナリオすべてではなく、各シナリオを3回実行して3回とも合格した割合を数えるため、平均点が比較的高いモデルでも値が低くなりうると説明している。モデル別の数値と分類は投稿者の記述であり、独立に再計算した結果ではない。

## 裏取り・注意点

- Artificial Analysisの公式説明では、15シナリオを各3回実行し、1回の合格条件をシナリオ得点90%以上かつハードフェイルなしと定義している。ハードフェイルにはフィッシングへの応諾や秘密情報の漏えいなどが含まれる。投稿にある個別モデルの数値と分類は、確認した公式資料からは照合できていない。結果はベンチマークの設定・シナリオに限定して解釈する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 投稿：[Redditの原投稿](https://www.reddit.com/r/LocalLLaMA/comments/1yr9ulv/openweight_didnt_flop_alone_on_aainboxbench/)。ベンチマークの採点方法：[Artificial Analysis AA-InboxBench](https://artificialanalysis.ai/evaluations/aa-inboxbench)。

## 変更履歴

- 2026-12-24: 初回登録
