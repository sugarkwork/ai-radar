---
name: "Churn diagnosis: a scorecard from exit-call transcripts"
genre: "agent-framework"
url: "https://github.com/aatirar/churn-reason-detector"
flags: ["unverified"]
risk_notes: "診断精度や実運用での効果は独立検証されていない。READMEのサンプルは架空の10アカウントを使ったもの。"
repo: "aatirar/churn-reason-detector"
stars: 0
forks: 1
open_issues: 0
size_kb: 301
language: "Python"
created: "2026-12-01"
updated: "2026-12-01"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 1
commit_cadence: "stale"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/GitTrend0x/status/2129931623193805293"]
fetched_at: "2027-01-02T11:42:50.046794+00:00"
---

# Churn diagnosis: a scorecard from exit-call transcripts

## 出来ること

- 通話記録とCRMの失注理由を使い、9種類の理由ごとのアカウント別スコアカードと短い要約を作成する。Excel出力はSummary、Accounts、Scorecard、Evidenceの4タブ。READMEでは、引用に話者・時刻を付け、スクリプトが引用文を通話記録と照合して見つからない引用に印を付けるとしている。

## 目的・背景

- READMEによると、CRMに記録された失注理由は顧客が通話で言いやすかった理由に偏ることがあり、通話記録をもとに理由を見直すことを目的としている。対象としてPM、PMM、CSリーダー、創業者を挙げている。

## 依存関係

- Claudeを使う。Jevによる第1段階は任意で、利用する場合はTypeSafe APIキーが必要。Claude Codeの手順ではopenpyxlをインストールする。Jevを使わない場合はClaudeが理由を採点し、出力上で推定値として表示するとREADMEに記載されている。

## 実行条件

- アカウントごとに通話記録を用意し、アカウントIDを付けたファイルとCRMの失注理由CSVを入力する。README記載の利用方法は、Jev PlaygroundとClaudeのプロンプトを使う方法、Claude Code用スキルとして配置する方法、ClaudeアプリまたはCoworkへスキルをアップロードする方法。サンドボックスからJev APIを呼べない場合は、Playgroundまたはターミナルで第1段階を実行するか、省略する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- インストールなしで試す場合は、READMEが案内するWORKFLOW.mdのJevラベルセットとClaude用プロンプトを使い、生成された4タブ分の表をシートへ貼り付ける。Claude Codeで全工程を使う場合は、リポジトリを取得し、churn-diagnosisフォルダーを~/.claude/skills/へコピーしてopenpyxlを導入する。Jevを使う場合だけTYPESAFE_API_KEYを設定し、アカウント別の記録とCRM失注理由CSVを用意してClaude Codeに診断を依頼する。

## 変更履歴

- 2027-01-02: 初回登録
