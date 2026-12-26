---
name: "Qwen4 35B A3B Q8とDeepseek Harnessで作ったボクセル作品の構成・所感"
genre: "article"
url: "https://www.reddit.com/r/LocalLLaMA/comments/1yj20zc/built_with_qwen_4_35ba3b_q8_took_an_afternoon_and/"
published: "2026-12-12"
flags: ["unverified"]
risk_notes: "投稿者の報告にあるハードウェア構成の詳細や再現手順は本文で確認できず、速度・コンテキスト値・自律動作の独立検証もない。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ai_hakase_/status/2132296022776754320"]
fetched_at: "2026-12-26T20:45:28.701413+00:00"
---

# Qwen4 35B A3B Q8とDeepseek Harnessで作ったボクセル作品の構成・所感

## テーマ

- Qwen4 35B A3B Q8とDeepseek Harnessを使ったボクセル作品の制作報告。

## 著者の主張

- 投稿者は、計画とサブエージェントのオーケストレーションを4回反復したと説明。モデルは最大8並列セッション、各526kコンテキストで稼働し、普段はオーケストレーターを含む4ストリームを動かしたという。単一ストリームではデコード速度が100〜110 tokens/sだったと報告している。ボクセルの一部で法線が反転し、バックフェースカリングによって特定角度から面が透ける問題が発生した。投稿者が原因の見立てを伝えた後に修正されたとしている。

## 裏取り・注意点

- 上記の設定値、性能、作業経過は投稿者自身の報告。投稿本文にはハードウェアの詳細や手順一式はなく、独立した再現確認もない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 投稿本文: https://www.reddit.com/r/LocalLLaMA/comments/1yj20zc/built_with_qwen_4_35ba3b_q8_took_an_afternoon_and/

## 変更履歴

- 2026-12-26: 初回登録
