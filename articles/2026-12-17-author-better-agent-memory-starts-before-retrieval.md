---
name: "Better Agent Memory Starts Before Retrieval"
genre: "article"
url: "https://huggingface.co/blog/adaptionlabs/better-agent-memory-starts-before-retrieval"
published: "2026-12-17"
flags: []
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/KOF97AI/status/2134865062703878358"]
fetched_at: "2026-12-21T07:23:09.143897+00:00"
---

# Better Agent Memory Starts Before Retrieval

## テーマ

- エージェントの長期記憶を、判断の背景を残す叙事的記憶と、日付・金額・制約を正確に残す原子的記憶に分ける設計。状態更新時は新しい状態を追加し、置き換えた旧状態を明示して履歴を保持する。

## 著者の主張

- 著者は記憶への書き込み時の情報抽出を重視する。自社評価では LongMemEval 90.6%、LoCoMo 88.2%、BEAM 61.3% と報告し、同じ評価条件で再評価した Mem0 OSS はそれぞれ 71.6%、82.2%、39.7% としている。LongMemEval の全文入力は 60.6%。長い会話では回答時の入力トークンを 97%、平均遅延を 45%、p95 遅延を 67% 削減したと報告する。

## 裏取り・注意点

- unverified。手法と数値は記事で確認したが、実用性・再現性は未確認。数値は著者による評価であり、独立実測ではない。著者はベンチマークごとに回答モデルと評価基盤を揃えたと説明する。削減率は長い会話の回答処理に関する値で、記憶抽出を含む総費用の削減率は不明。掲載先は Hugging Face の Community Article。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Hugging Face 掲載の Adaption Labs 記事。著者欄に Bargav Jagatha、Sudip Roy、Brittnee Anderson を表示。記事末尾には Adaption Labs の原記事へのリンクもある。

## 変更履歴

- 2026-12-22: 初回登録
