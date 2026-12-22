---
name: "GitHubの偽修正コメントがPowerShell経由でマルウェアを配布"
genre: "article"
url: "https://www.bleepingcomputer.com/news/security/fake-fixes-in-openai-codex-claude-code-github-issues-push-malware/"
published: "2026-12-19"
flags: ["unverified"]
risk_notes: "記事の調査対象は報道時点のキャンペーンであり、最終ペイロードは未特定と記事は述べている。ThreatFoxのIOC記録も裏付けの手がかりだが、独立した実機検証や現在の感染状況を示すものではない。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/TiagerBao/status/2134972662757867799"]
fetched_at: "2026-12-22T07:33:48.250762+00:00"
---

# GitHubの偽修正コメントがPowerShell経由でマルウェアを配布

## テーマ

- GitHubのIssueに投稿された、個別の不具合に合わせた偽の修正コメントを通じたマルウェア配布事例。OpenAI CodexやAnthropic Claude CodeのIssueのほか、複数の別プロジェクトも対象として報じている。

## 著者の主張

- BleepingComputerは、匿名研究者が45リポジトリにまたがる36アカウントから50件の悪意あるコメントを確認したと報道。コメントはIssue本文のエラー文字列やバージョン情報を使って修正を装い、PowerShellで実行する1行コマンドへ誘導するという。記事によれば、コマンドは分割した文字列からドメインを組み立てて内容を取得し、メモリ上で実行する。記事には危険なコマンド例が載っているが、実行を勧めるものではない。研究者はAI生成の可能性を示唆したものの、記事は未確認としている。

## 裏取り・注意点

- 記事はClaude CodeのIssue投稿者が実行後に問題が直ったように見えたと返信した例も紹介するが、これは投稿者の報告であり独立した動作検証ではない。ThreatFoxのIOC記録にはPowerShell User-Agentに応答する第1段階ローダー、ZIPから抽出される偽装WinObjのruntime.exe、Unknown Loader分類の記述がある。BleepingComputerは最終ペイロードを特定していない。記事の掲載時点やIOC情報から、現在の配布状況・全被害範囲までは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事: https://www.bleepingcomputer.com/news/security/fake-fixes-in-openai-codex-claude-code-github-issues-push-malware/\nThreatFox IOC記録: https://threatfox.abuse.ch/ioc/2109387/

## 変更履歴

- 2026-12-22: 初回登録
