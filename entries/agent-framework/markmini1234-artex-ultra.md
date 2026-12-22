---
name: "ARTEX Ultra"
genre: "agent-framework"
url: "https://github.com/markmini1234/ARTEX-Ultra"
repo: "markmini1234/ARTEX-Ultra"
license: "AGPL-3.0"
stars: 1216
language: "Go"
created: "2026-12-06"
updated: "2026-12-14"
forks: 676
open_issues: 7
commits_30d: 30
commit_cadence: "daily"
commits_90d: 100
size_kb: 16959
archived: false
flags: ["unverified"]
risk_notes: "READMEは、許可のない対象へのスキャン・調査・侵入を禁止し、所有または明示的な書面許可のある隔離環境での検証を求めている。機能・効果の記述はREADMEによるもので、独立した実用性や再現性の確認はない。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/RoundtableSpace/status/2135114333382234258"]
fetched_at: "2026-12-22T01:59:27.709301+00:00"
---

# ARTEX Ultra

## 出来ること

- READMEによると、GoバックエンドとNext.jsフロントエンドを備えた自律型ペネトレーションテスト基盤。複数のLLMエージェントによるテスト、ツール呼び出しのポリシーゲートと監査、脅威情報フィードの取り込み、検知ルールの検証・承認・バージョン管理を提供すると説明されている。Sigma、YARA、Suricata形式の取り込みにも対応すると記載されている。

## 目的・背景

- 作者は、エージェントの実行を制御・監査し、脅威情報や検知ルールを承認付きで扱う防御・検知基盤として説明している。READMEは利用を許可された環境内の防御・検知目的に限定し、未許可のシステムへの操作を禁止している。

## 依存関係

- READMEにはGoバックエンド、Next.jsフロントエンド、PostgreSQLの使用が記載されている。詳細なバージョンや全依存関係は、提示されたREADME本文から確認できない。

## 実行条件

- READMEは単一のGoバイナリにNext.jsフロントエンドを埋め込み、データをPostgreSQLに保存すると説明している。必要なバージョン、導入手順、ハードウェア条件は提示された本文から確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: READMEではUIとエージェント生成レポート・要約・チャット返信を日本語に切り替え可能と説明。内部推論プロンプトは元の言語のままとされる。（出典: https://github.com/markmini1234/ARTEX-Ultra）

## 最短手順

- 提示されたREADME本文では、実行までの具体的な導入・起動手順を確認できない。

## 変更履歴

- 2026-12-22: 初回登録
