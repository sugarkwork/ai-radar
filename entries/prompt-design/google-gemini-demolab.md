---
name: "Gemini DemoLab"
genre: "prompt-design"
url: "https://github.com/google-gemini/demolab"
repo: "google-gemini/demolab"
license: "Apache-2.0"
flags: ["unverified"]
risk_notes: "READMEの性能評価は作者側の報告で、独立した評価結果は確認していない。"
stars: 1813
forks: 93
open_issues: 1
size_kb: 23
language: "unknown"
created: "2026-10-20"
updated: "2026-11-27"
archived: false
commits_30d: 5
commits_90d: 6
commit_cadence: "weekly"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/chasen_liao/status/2126574298899107930"]
fetched_at: "2026-11-29T00:31:47.589213+00:00"
---

# Gemini DemoLab

## 出来ること

- Geminiチームが作成・テストしたエージェントスキルを提供する。複数のサブエージェントで調査し、一次資料を検証して引用付きレポートをまとめる `deep-research` と、依頼に合わせてWebサイトやWebアプリを設計・構築する `gemini-frontend-design` が含まれる。

## 目的・背景

- コーディングエージェントに、必要なときに再利用できる制作方針やワークフローを与えるためのスキル集。READMEは、常時プロンプトを膨らませずに必要な指針を提供することを説明している。

## 依存関係

- READMEにはVercel skills CLI、Context7 skills CLI、Antigravity、Claude Code、Cursor、Codexを通じた導入手順が記載されている。個別スキルのインストールには各CLIまたは対応環境を使う。

## 実行条件

- READMEは個別スキルまたはDemoLabプラグイン全体の導入を案内している。具体的なモデル要件や実行環境のバージョン条件はREADMEでは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Vercel skills CLIを使う場合は、たとえば `npx skills add google-gemini/demolab --skill deep-research` で個別スキルを追加する。READMEには他の対応環境向けの導入コマンドも掲載されている。

## 変更履歴

- 2026-12-04: 初回登録
