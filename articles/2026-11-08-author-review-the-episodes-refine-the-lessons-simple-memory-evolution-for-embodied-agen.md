---
name: "Review the Episodes, Refine the Lessons: Simple Memory Evolution for Embodied Agents"
genre: "article"
url: "https://arxiv.org/abs/2611.11509"
published: "2026-11-08"
flags: ["unverified"]
risk_notes: "unverified。論文の手法と数値は著者らのベンチマーク報告であり、ここでは独立に再現・実測していない。対象は身体性エージェントの実験設定で、Claude Codeへの有効性や転用可能性は確認されていない。"
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/N01ennn/status/2122687063115899207"]
fetched_at: "2026-12-23T02:26:05.915852+00:00"
---

# Review the Episodes, Refine the Lessons: Simple Memory Evolution for Embodied Agents

## テーマ

- 訓練エピソード後に実行履歴を振り返り、次の試行に使うテキスト作業メモリを更新するSimplEvoを提案する、身体性エージェント向けの研究論文。

## 著者の主張

- 著者らは、単一の訓練デモから座標に依存しないタスクメモリを一度作成し、各訓練エピソード後に軌跡と結果を振り返って、手順・完了・復旧に関する bounded working memory を書き直す方法を説明している。作業メモリは訓練時だけ更新し、テスト時には両メモリを固定する。論文の報告では、EBenchでGPT-6-Astraの成功率が直接制御の46.7%から81.7%に上昇した。これは著者らの実験結果であり、独立検証ではない。

## 裏取り・注意点

- 手法、訓練とテストの分離、各エピソード後に一回の振り返りターンを設ける流れは、論文本文と付録のインターフェース説明で確認できる。実験はロボット操作ベンチマーク上の身体性エージェントを対象としている。Claude Codeで同様の記憶更新が有効か、また一般的なコーディング作業へどこまで適用できるかは論文から確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Yifei Yaoほか「Review the Episodes, Refine the Lessons: Simple Memory Evolution for Embodied Agents」arXiv:2611.11509。arXivの掲載情報で公開日を2026-11-08と確認。本文の手法説明および付録A.3に、訓練エピソード後の振り返りと作業メモリ更新の具体的手順がある。

## 変更履歴

- 2026-12-23: 初回登録
