---
name: "CSM Local"
genre: "coding-agent"
url: "https://github.com/NovasPlace/csm-local"
repo: "NovasPlace/csm-local"
license: "MIT"
stars: 1
language: "Rust"
created: "2026-10-18"
updated: "2026-12-13"
forks: 0
open_issues: 0
commits_30d: 16
commit_cadence: "weekly"
commits_90d: 44
size_kb: 658
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿はCSM Local 0.3.0と記載する一方、公式READMEは0.5.0を対象としている。READMEの0.5.0の記述を元投稿の対象版の仕様として扱えない。 元投稿は0.3.0、確認できた公式READMEは0.5.0です。READMEの0.5.0の説明を元投稿の0.3.0にそのまま適用できるかは未確認です。README記載のWindows 11 x64でのテストは配布者の説明であり、独立した動作確認ではありません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Novak253/status/2122454819952599348"]
fetched_at: "2026-12-22T08:46:06.360602+00:00"
---

# CSM Local

## 出来ること

- 公式README（0.5.0）は、Claude CodeとCodexのセッション向けに、ローカルの活動記録、保存したメモリ、セッション開始・再開・圧縮時のブリーフィング、同一プロジェクト内のセッション間メッセージングを説明しています。MCPツールとホスト側フックを使う構成です。元投稿は0.3.0について、短い活動記録、保存した決定や教訓、新しいセッションへのブリーフィング、任意のメッセージングを述べています。これらの機能は投稿者またはREADMEの記述であり、独立した実機検証結果ではありません。

## 目的・背景

- コーディングエージェントのプロジェクト記憶とセッション引き継ぎをローカルに置くことを目的とするツールとして説明されています。READMEによれば、CSM自体はAIモデルをホストせず、CSMアカウント、サブスクリプション、APIキーを要求しません。モデルへのアクセスには既存のClaude CodeまたはCodexアカウントが必要とREADMEに記載されています。

## 依存関係

- READMEはホストのフックとCSMのMCPツールを利用すると説明しています。追加の依存関係は、提供されたREADME部分からは確認できません。

## 実行条件

- README記載の配布物はWindows x64向けで、無料のMITライセンス、署名なし、Windows 11 x64でテスト済みとされています。これは配布者の説明です。実行条件や機能を独立に確認したものではありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 元投稿にある任意メッセージングの手順は ` .\csm.exe setup --messaging --yes ` を実行してからホストを再読み込みすることです。手順の出典は投稿本文です。READMEは0.5.0であり、0.3.0におけるこの手順の再現性や実用性は未確認です。

## 変更履歴

- 2026-12-22: 初回登録
