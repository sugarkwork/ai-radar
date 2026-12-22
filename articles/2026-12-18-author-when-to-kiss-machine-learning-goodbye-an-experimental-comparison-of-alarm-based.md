---
name: "When to KISS Machine Learning Goodbye? An Experimental Comparison of Alarm-Based Prescriptive Process Monitoring Techniques"
genre: "article"
url: "https://arxiv.org/abs/2612.30534"
published: "2026-12-18"
flags: ["unverified"]
risk_notes: "論文の実験結果は過去のイベントログを用いたオフライン評価であり、実運用での介入効果や現場での再現性を示すものではない。著者らもこの制約を記載している。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/arnaudmercier/status/2135055751496249684"]
fetched_at: "2026-12-21T17:31:04.175314+00:00"
---

# When to KISS Machine Learning Goodbye? An Experimental Comparison of Alarm-Based Prescriptive Process Monitoring Techniques

## テーマ

- 進行中の業務プロセスで望ましくない結果を予測し、いつ警報を出して介入するかを決める「警報型・処方的プロセス監視」を対象に、単純なヒューリスティックと機械学習の手法を実験比較する研究論文。

## 著者の主張

- 著者らは、3種のヒューリスティックと5種の機械学習手法を、4つの公開イベントログ、2種の予測モデル、4つのコスト設定で比較したと報告する。論文の要約では、32の実験構成で各手法あたり28,000件を評価し、ヒューリスティックが機械学習と同等以上だったペア比較は52.9%とされる。コストを明示的に考慮することがモデルの複雑さより重要で、双方がコストを考慮する条件では単純な期待コスト方式がコスト考慮型の機械学習にほぼ並んだ、というのが著者らの結論。これらは論文の実験結果の報告であり、独立した実測結果ではない。

## 裏取り・注意点

- 論文本文には手法の説明、実験設計、統計評価、工学的推奨事項があり、再現用データ、統計コード、手法コード、プロンプト、データセットへのリンクを含む配布資料の案内も記載されている。著者らは、過去ログのオフライン再生では現場のフィードバック、資源競合、組織上の摩擦、担当者が警報に従うかを捉えられず、実運用の介入効果は確認できないと明記する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv掲載の論文本文および書誌情報。https://arxiv.org/abs/2612.30534

## 変更履歴

- 2026-12-22: 初回登録
