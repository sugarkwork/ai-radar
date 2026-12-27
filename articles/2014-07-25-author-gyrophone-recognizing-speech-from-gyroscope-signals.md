---
name: "Gyrophone: Recognizing Speech from Gyroscope Signals"
genre: "article"
url: "https://www.usenix.org/conference/usenixsecurity14/technical-sessions/presentation/michalevsky"
published: "2014-07-25"
flags: ["unverified"]
risk_notes: "本論文の実験対象はスマートフォン等であり、Apple Silicon MacBookのセンサーや投稿文にある開発者の実装への適用は確認できない。論文の実験結果は著者らの報告で、今回独立に再現していない。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/davidd_ai/status/2124777198037168316"]
fetched_at: "2026-12-27T09:59:09.462076+00:00"
---

# Gyrophone: Recognizing Speech from Gyroscope Signals

## テーマ

- ジャイロスコープの信号から周囲の音声に関する情報を得る研究。USENIX掲載の論文は、スマートフォンに搭載されたMEMSジャイロを対象にしている。

## 著者の主張

- 著者らは、ジャイロから得られる200 Hz未満の低周波情報を信号処理と機械学習で分析し、話者識別や音声の一部認識が可能だったと報告している。単一端末では明瞭な会話音声を完全再構成できず、限定された数字語彙での認識実験や、複数端末の信号を組み合わせる方法も扱う。

## 裏取り・注意点

- この掲載ページと論文が裏付けるのは、著者らがスマートフォン等で報告した研究内容。投稿文にあるMacBook Proの内蔵センサー、Apple Siliconでの高頻度データ取得、タップやスピーカー振動の検出は本資料では確認できず、MacBook上での音声認識能力も未確認。論文は方法と実験結果を記載した一次資料だが、今回の独立再現は行っていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- USENIX掲載の論文ページおよび論文PDF。

## 変更履歴

- 2026-12-27: 初回登録
