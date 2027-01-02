---
name: "code-vad: Explainable Pure-Code Streaming Voice Activity Detection in 18 KiB of C99"
genre: "article"
url: "https://arxiv.org/abs/2612.49265"
published: "2026-12-30"
flags: ["unverified"]
risk_notes: "性能値は著者が論文で報告した結果で、独立した再測定ではありません。論文は開発データでの選択への接触を開示し、封印テストセットでの検証は未完了としています。実用環境での再現性は未確認です。"
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/OLDPANN/status/2139222239975469233"]
fetched_at: "2027-01-02T16:25:46.817812+00:00"
---

# code-vad: Explainable Pure-Code Streaming Voice Activity Detection in 18 KiB of C99

## テーマ

- ニューラルネットワークや外部ランタイムを使わない、16 kHzストリーミング音声活動検出（VAD）の設計と解析。

## 著者の主張

- 著者らは、C99実装に音響特徴、13クラス正則化QDA、2状態HMMを組み合わせた手法を提示しています。論文では、10 msフレーム処理、857個のガウスパラメータ、開発データ上の誤報率・遅延・処理速度を報告しています。これらは著者による報告値です。

## 裏取り・注意点

- 論文本文が手法と実験結果の一次資料です。著者らは開発データでのモデル選択への接触を開示し、封印テストセットの評価は保留中と記しています。また、実世界音声や babble 条件では比較対象のニューラルモデルが上回る結果も報告しています。独立した実装確認や再測定は行っていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページおよび本文: https://arxiv.org/abs/2612.49265

## 変更履歴

- 2027-01-02: 初回登録
