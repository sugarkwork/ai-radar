---
name: "Frontier Orchestration"
genre: "agent-framework"
url: "https://github.com/bebecap/frontier-orchestration"
repo: "bebecap/frontier-orchestration"
license: "MIT"
stars: 2
language: "Python"
created: "2026-11-17"
updated: "2026-12-17"
forks: 0
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 8
size_kb: 1158
archived: false
flags: ["unverified"]
risk_notes: "READMEの評価値は2026-11-16の小規模データセットでの測定として記載されており、作者の報告。利用者の環境やタスクでの効果は未確認。READMEに記載のない料金・各サービスの利用条件は不明。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/GitTrend0x/status/2124133334456373652"]
fetched_at: "2026-12-26T14:10:33.093044+00:00"
---

# Frontier Orchestration

## 出来ること

- タスクごとにモデルを選び、判定ゲートで act・ESCALATE・REJECT を決める。1〜4件のブラインドレビューを並列で実行し、指摘を triage で分類する。学習用の記録台帳も備える。READMEは、別ベンダーのモデルによるレビューや複数の判定エンジンを説明している。

## 目的・背景

- 高い影響のある作業を Claude、Codex、Gemini などに振り分け、別ベンダーのモデルで結果をレビューするための仕組みとして説明されている。READMEに示された評価は小規模データセットに基づく作者の測定で、実際の作業品質や費用削減を示すものではない。

## 依存関係

- READMEによると、スキル自体はPython標準ライブラリのみを使用する。判定エンジンにはホスト型TypeSafe Jev、セルフホスト型OpenJev、Codiv上のOpenJev、互換サーバー、ローカルルールのoffが挙げられている。

## 実行条件

- Python 3.9以降、macOSまたはLinux。READMEでは、セルフホストOpenJevをMacで使う場合はApple siliconと約14 GBのダウンロード、メモリ24 GB以上を推奨し、LinuxではNVIDIA GPUとNVIDIA runtime付きDockerが必要としている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeでは `/plugin marketplace add bebecap/frontier-orchestration`、続けて `/plugin install frontier-orchestration@frontier-orchestration` を実行し、セッション内で `/frontier-orchestration:setup` を実行する。READMEにはCodex向けの `codex plugin marketplace add bebecap/frontier-orchestration` と `codex plugin add frontier-orchestration@frontier-orchestration`、また `npx skills add bebecap/frontier-orchestration --skill frontier-orchestration` による導入も記載されている。

## 変更履歴

- 2026-12-26: 初回登録
