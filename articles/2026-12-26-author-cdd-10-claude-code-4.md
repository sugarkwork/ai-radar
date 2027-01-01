---
name: "コンビニ駆動開発（CDD）：コンビニ勤務10年の経験でClaude Codeを4並列で回す"
genre: "article"
url: "https://zenn.dev/guiltybow/articles/claude-code-convenience-store"
published: "2026-12-26"
flags: ["unverified"]
risk_notes: "4チーム並列で開発速度が4倍になるかは著者も未計測。4窓で数時間に週間利用枠の消費率が約20ポイント増えたという数値は著者の報告で、独立実測ではない。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/KOF97AI/status/2137780640087253383"]
fetched_at: "2027-01-01T04:37:19.806382+00:00"
---

# コンビニ駆動開発（CDD）：コンビニ勤務10年の経験でClaude Codeを4並列で回す

## テーマ

- Claude Codeを使ったAI駆動開発で、作業指示、権限、確認、引き継ぎを整え、複数チームを並行運用する著者独自の「コンビニ駆動開発（CDD）」の実践例。

## 著者の主張

- 著者は、独自の `/pl` コマンドでMarkdown形式の作業指示書を作り、「何を作るか」「どう作るか」「何をしてはいけないか」「どうなれば完成か」を記載すると説明している。中断時には完了作業、未確認事項、中断理由、次の作業を引き継ぎノートに記録する。subagentにsupervisor、implementer、verifier、reviewer、readme-updaterの役割を割り当て、実装・テスト担当が独断でPlanを変更せず、仕様変更は承認に回す運用を示す。`/design`、`/nb`、`/review`、`/pl`、`/go`、`/save`、`/close` に工程を分け、Git worktreeで作業ディレクトリとブランチを分けてClaude Codeを4チーム並行稼働させている。著者は4倍の開発速度は未計測とし、4窓で数時間に週間利用枠の消費率が約20ポイント増えたと報告している。

## 裏取り・注意点

- 上記の運用内容と利用枠の数値は記事に記載された著者の説明・報告であり、独立した実装検証や利用量の測定結果ではない。記事は手順・運用設計を共有するナレッジ記事として採用。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [コンビニ駆動開発（CDD）：コンビニ勤務10年の経験でClaude Codeを4並列で回す](https://zenn.dev/guiltybow/articles/claude-code-convenience-store)

## 変更履歴

- 2027-01-01: 初回登録
