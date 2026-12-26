---
name: "DeepSeek Harnessで複数エージェントを使った3Dボクセルゲーム制作の報告"
genre: "article"
url: "https://x.com/ai_hakase_/status/2132296021891784958"
published: "2026-12-14"
flags: ["unverified"]
risk_notes: "並列数、コンテキスト長、速度、トークン量、GPU、Swift Q8の動作、制作結果は投稿者の報告で、独立確認されていません。確認したDeepSeek Harness公式READMEは現行のAgent Team機能を説明していますが、投稿のAGENT.md・/plan手順や記載の数値は裏付けていません。記載手順の実用性・再現性も未確認です。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ai_hakase_/status/2132296021891784958"]
fetched_at: "2026-12-26T20:42:43.582581+00:00"
---

# DeepSeek Harnessで複数エージェントを使った3Dボクセルゲーム制作の報告

## テーマ

- DeepSeek Harnessで計画とサブエージェントへの分業を使い、3Dボクセルゲームを制作したという投稿者の事例報告。

## 著者の主張

- 投稿者は、AGENT.mdに統括役を定義してteammatesを有効にし、/planで作業計画を作成・承認した後にエージェントが分担を決める構成を説明しています。最大8並列・各526kコンテキストを設定し、実運用ではオーケストレーター1体とサブエージェント3体を使ったとのことです。シングル時のデコード速度を100–110 t/s、全セッション合算のトークン量を250Mと報告し、その大半はキャッシュ済み入力だったと述べています。また、ボクセルの2面で法線が反転し、背面カリングにより特定角度から透明に見える不具合があり、人が原因を言語化した後に修正できたとしています。最終の4回目にはSwift Q8も試し、問題なく動作したとの報告です。

## 裏取り・注意点

- DeepSeek Harness公式Agent Team READMEは、Team機能が共有タスクボードを提供し、既存のサブエージェント機能と組み合わせて使うこと、Teamの有効化やteammatesの起動方法を説明しています。ただし確認したREADMEは、投稿にあるAGENT.mdで統括役を定義する手順、/planの挙動、並列数・コンテキスト長・速度・トークン量、GPUやSwift Q8の動作を裏付けていません。これらは投稿者の報告として扱い、他環境での結果や再現性は未確認です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 投稿者の事例報告：[X投稿](https://x.com/ai_hakase_/status/2132296021891784958)。機能の照合：[DeepSeek Harness公式Agent Team README](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/team/agent-team/README.md)。

## 変更履歴

- 2026-12-26: 初回登録
