---
name: "unprompted"
genre: "coding-agent"
url: "https://github.com/mocasus/unprompted"
repo: "mocasus/unprompted"
license: "MIT"
language: "JavaScript"
created: "2026-11-29"
updated: "2026-12-05"
forks: 37
open_issues: 0
commits_30d: 31
commit_cadence: "daily"
commits_90d: 47
size_kb: 42941
archived: false
stars: 753
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/TheArthiAI/status/2129874568403935330"]
fetched_at: "2027-01-02T12:37:21.444313+00:00"
---

# unprompted

## 出来ること

- AIコーディングエージェントにデザイン方針と6つの契約（Direction、Structure、Words、Access、Motion & Media、Evidence）を適用し、67項目のチェックで成果物を監査する。READMEには監査、修正候補のdry-run、CI用ゲートのCLI例がある。

## 目的・背景

- READMEでは、エージェントが動作するコードを生成しても視覚的な方向性を欠き、定型的なデザインや未検証の主張を含む場合があることを課題として挙げる。方針を宣言し、規則に沿って構築し、検査結果と未確認事項を報告する手順を提示している。

## 依存関係

- READMEは依存関係0と記載し、Node.js 20以上のバッジを掲載している。

## 実行条件

- README記載の実行例は `npx github:mocasus/unprompted audit ./src --strict`、`npx github:mocasus/unprompted fix ./src --dry-run`、`npx github:mocasus/unprompted audit ./src --gate`。Node.js 20以上のバッジがある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- プロジェクトで既存の `DESIGN.md` またはデザインシステムに従う。方針がない場合は7つの archetype から選ぶ。続いて `npx github:mocasus/unprompted audit ./src --strict` で監査し、`fix ./src --dry-run` で安全な自動修正候補を確認する。CIでゲートを使う場合は `audit ./src --gate` を実行する。READMEは証拠が未確認の場合の判定を `INCOMPLETE` と説明している。

## 変更履歴

- 2027-01-02: 初回登録
