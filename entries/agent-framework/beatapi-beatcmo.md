---
name: "BeatCMO"
genre: "agent-framework"
url: "https://github.com/BeatAPI/BeatCMO"
repo: "BeatAPI/BeatCMO"
license: "MIT"
stars: 11
language: "Python"
created: "2026-11-27"
updated: "2026-11-27"
forks: 0
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 1685
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/kkkeric_ai/status/2126556703889989739"]
fetched_at: "2026-11-29T03:34:32.821242+00:00"
---

# BeatCMO

## 出来ること

- Claude Code、Codex、Cursor、Gemini CLIなどのエージェント向けに、マーケティング調査・戦略策定・施策作成を行う29の専門CMOスキルと制御用の`/start-here`を提供する。READMEではWeb検索、JavaScript描画ページの読み取り、SEOデータ取得、複数ソーシャルプラットフォーム対応、画像・動画などの制作、証拠ログや検証スクリプトによる主張確認を説明している。作者は`/growth-diagnosis`の自社サイト実行例について、3つの自動品質ゲートを通過し、サイトのインデックス設定漏れを発見したと報告している。これはREADME上の作者報告であり、独立した動作確認ではない。

## 目的・背景

- 一般的なマーケティング用プロンプトが検索量、競合価格、コンバージョン実績などを捏造しうるという課題に対し、調査根拠の記録、共有戦略文書、検証ゲートを組み合わせ、マーケティング作業を調査から改善まで支援することを目的としている。

## 依存関係

- BeatAPIキーを使う構成が案内されている一方、READMEはキーなしのベースライン動作も明記している。BeatAPI MCP接続は任意。

## 実行条件

- Claude Code、Codex、Cursor、Gemini CLIおよびAgent Skills対応ホストを対象としている。インストール例は`npx skills add BeatAPI/BeatCMO`。

対応言語: READMEが明示する`/growth-diagnosis`のレポート言語は英語（既定）と中国語（`--lang zh`）。他機能の入出力言語、他の自然言語対応範囲はREADME抜粋から確認できない。（出典: https://github.com/BeatAPI/BeatCMO）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `npx skills add BeatAPI/BeatCMO`で導入し、`/growth-diagnosis <url>`または`/start-here <url>`を実行する。BeatAPI連携を使う場合は`BEATAPI_API_KEY`を設定するか、任意のMCP接続を構成する。

## 変更履歴

- 2026-12-04: 初回登録
