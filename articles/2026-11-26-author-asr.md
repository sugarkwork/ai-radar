---
name: "日本語 ASR を音声対話向けに追加学習して公開：相づちの取りこぼしと雑音での幻聴を減らす"
genre: "article"
url: "https://engineering.dena.com/blog/2026/11/asr-finetuning-voice-dialogue/"
published: "2026-11-26"
flags: ["unverified"]
risk_notes: "評価結果と追加学習の効果は記事執筆者らの報告であり、独立した再現確認はありません。Haas-ja-v1.0の学習コードは公開されていないと記事に記載されています。"
type: "article"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/DeNAxAI_NEWS/status/2125881398628429922"]
fetched_at: "2026-12-31T06:45:20.917889+00:00"
---

# 日本語 ASR を音声対話向けに追加学習して公開：相づちの取りこぼしと雑音での幻聴を減らす

## テーマ

- 音声対話向けの日本語ASRとしてNemotron、Parakeet-ja、Haas-ja-v1.0を比較し、短い相づちの取りこぼしや雑音だけの入力への誤書き起こしを減らす追加学習を解説する記事。

## 著者の主張

- 著者らは、Nemotronで発話末尾から0.5秒まで損失を計算する方法、学習率5e-5、音量を1本ごとに−35〜+5dBで揺らす方法などを紹介しています。Parakeet-jaとHaas-ja-v1.0では、空文字列を正解とする雑音音声を学習データに加えたと説明しています。記事内の評価では、Nemotronの相づち読みCERが54.8%から17.3%、雑音だけの40本で誤書き起こししたParakeet-jaが38本から0本、Haas-ja-v1.0が6本から0本になったと報告しています。

## 裏取り・注意点

- 記事本文に、比較対象、データセット、評価セットの構成、指標、学習設定、結果および評価上の限界が記載されています。著者らはReazonSpeechの評価値を参考値とし、Parakeet-jaやHaas-ja-v1.0の学習データとの重複可能性にも注意を促しています。ここに記した数値と効果は記事の報告であり、独立実測ではありません。Haas-ja-v1.0の学習コードは公開されていないと記事に記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [DeNA Engineering: 日本語 ASR を音声対話向けに追加学習して公開](https://engineering.dena.com/blog/2026/11/asr-finetuning-voice-dialogue/)

## 変更履歴

- 2026-12-31: 初回登録
