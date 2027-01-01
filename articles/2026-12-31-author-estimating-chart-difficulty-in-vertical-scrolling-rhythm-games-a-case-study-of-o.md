---
name: "Estimating Chart Difficulty in Vertical Scrolling Rhythm Games: A Case Study of osu!mania"
genre: "article"
url: "https://arxiv.org/abs/2612.50971"
published: "2026-12-31"
flags: ["unverified"]
risk_notes: "評価値は論文著者が報告した結果で、独立した再現・実機検証は確認していない。対象はosu!maniaの譜面難易度推定であり、他のリズムゲームへの一般化は確認されていない。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/arnaudmercier/status/2138970307629076906"]
fetched_at: "2027-01-01T13:24:56.712664+00:00"
---

# Estimating Chart Difficulty in Vertical Scrolling Rhythm Games: A Case Study of osu!mania

## テーマ

- 縦スクロール型リズムゲームの譜面について、プレイ成績がまだ集まっていない段階で難易度を推定する方法を、osu!maniaを事例に検討する研究論文。

## 著者の主張

- 論文では、同じプレイヤーが180日以内にプレイした譜面同士の最高精度を比較して学習データを作り、ノート列と判定許容時間を入力する畳み込みネットワークと自己注意機構を用いて譜面を評価する手法を説明している。著者の報告では、4キー譜面の比較で788,061件・4,266アカウントを用い、3ネットワークのアンサンブルが重み付きペア精度77.29%を達成した。7キーの別検証では80.13%と報告されている。これらは論文中の実験設定における著者報告値である。

## 裏取り・注意点

- arXivの論文ページで著者、要旨、提出日を確認した。手法と数値は論文の記載を要約したもので、独立した再現や実機での動作確認は未確認。報告値は論文に記載されたデータ分割・比較対象・評価条件の範囲で解釈する必要がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ: https://arxiv.org/abs/2612.50971

## 変更履歴

- 2027-01-01: 初回登録
