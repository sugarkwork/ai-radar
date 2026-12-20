---
name: "How many neurons does a model use to store someone’s birthday?"
genre: "article"
url: "https://transformer-circuits.pub/2026/birthyears/"
published: "2026-12-18"
flags: ["unverified"]
risk_notes: "unverified。結果は著者の報告に基づく。実用性・再現性は独立に未確認。"
type: "article"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/NFT_Chen/status/2134711628205826133"]
fetched_at: "2026-12-20T23:36:09.764676+00:00"
---

# How many neurons does a model use to store someone’s birthday?

## テーマ

- Adam PearceとJoshua Batsonによる、LLMの知識が個々のニューロンに集中する場合と、多数に分散する場合を調べた研究。Nemotron 3 Ultraを中心に人物の出生年の想起を解析する。

## 著者の主張

- 著者らは後半層のルーティング対象エキスパートの出力を無効化し、活性化の高いニューロンを順に戻して正しい年の最終桁の対数オッズ低下を80%回復するまでの数を測定した。有名人では単一ニューロンで回復する例が多い一方、知名度の低い人物では数十〜数百を要することがあるという。単一ニューロンの除去で有名人の予測年が変わった割合は約1%と報告する。

## 裏取り・注意点

- 一次記事で操作方法、回復基準、モデル間比較の設定差を確認した。十分性と必要性は別の指標。著者は表面的な特徴を介した分散表現を説明仮説として提示している。結果の独立再現は未確認。記事はmethods.mdに再現手順があると案内するが、その内容は今回未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Transformer Circuits Thread、Adam Pearce and Joshua Batson、2026-12-18。https://transformer-circuits.pub/2026/birthyears/

## 変更履歴

- 2026-12-20: 初回登録
