---
name: "Serenity.skill"
genre: "finance-quant"
url: "https://github.com/muxuuu/serenity-skill"
repo: "muxuuu/serenity-skill"
flags: ["unverified"]
risk_notes: "unverified。実用性・再現性や投資成果は独立検証していない。READMEではCodex CLI 0.147.0でのオフライン検証を報告しているが、Claude Codeのモデル呼び出しは未実測。"
stars: 4227
forks: 642
open_issues: 5
size_kb: 80
language: "Python"
created: "2026-05-04"
updated: "2026-10-11"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 1
commit_cadence: "stale"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/ruyi3699/status/2133977089737183304"]
fetched_at: "2026-12-23T09:27:18.302010+00:00"
---

# Serenity.skill

## 出来ること

- READMEによれば、投資テーマを産業チェーンに分解し、供給制約や競争環境を調べ、企業・基金の研究優先順位を整理する。公告、財報、顧客、産能などの証拠とリスクを確認する研究手法を提供する。取引執行や利益保証は対象外。

## 目的・背景

- Serenity氏の公開情報から観察した産業チェーン研究の方法を構造化した独立プロジェクト。研究優先順位、証拠の整理、反証条件、次の確認事項の作成を支援する。

## 依存関係

- Skillを読み込めるAgentクライアントと、そのクライアント側の検索・ブラウザー・公告データ取得ツールが必要。リアルタイム相場サービスやデータアカウントは付属しない。研究自体にPythonは不要。保守用の構造チェックにはPython 3を使用する。

## 実行条件

- READMEにCodexとClaude Codeの導入先を記載。その他の対応クライアントでは各クライアントの文書に従う。作者はCodex CLI 0.147.0で新版の読み込みとオフライン資料による主張の検討を実施したと報告。OS別の対応保証はREADMEに記載なし。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのCodex向け手順。`git clone https://github.com/muxuuu/serenity-skill.git` を実行し、`cd serenity-skill` で移動する。Bashで `SERENITY_DIR="$HOME/.agents/skills/serenity-skill"`、`mkdir -p "$SERENITY_DIR"`、`cp -R SKILL.md LICENSE references assets examples agents "$SERENITY_DIR"/` を順に実行する。新しいCodexセッションで `$serenity-skill 研究现在 A 股 AI 半导体产业链，说明优先研究方向、证据和反方理由。` と呼び出す。既存版があれば検索対象外へバックアップしてから導入する。

## 変更履歴

- 2026-12-23: 初回登録
