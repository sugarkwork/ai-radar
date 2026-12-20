---
name: "code-review-gate-skill"
genre: "coding-agent"
url: "https://github.com/kyy-logs/code-review-gate-skill"
repo: "kyy-logs/code-review-gate-skill"
license: "MIT"
stars: 528
language: "Python"
created: "2026-10-29"
updated: "2026-12-20"
forks: 11
open_issues: 2
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 100
size_kb: 465
archived: false
flags: ["unverified"]
risk_notes: "投稿本文の星数は472、提供された計測値は528。取得時点の違いかは確認できないため、投稿の数値を現況として扱わない。"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/GitTrend0x/status/2120841656752590871"]
fetched_at: "2026-12-20T23:21:24.659028+00:00"
---

# code-review-gate-skill

## 出来ること

- 差分、周辺ソース、テスト、プロジェクト規則を読み、behavior-review、test-coverage、repo-guard、impact-analysisの各プローブが個別のJSONを作成します。JSONからレポートとゲート判定を生成し、ソースの鮮度、必須プローブの失敗、未解決のhigh判定をマージ阻止条件にします。READMEによれば、ビルド・テスト実行・カバレッジレポートは必須ではなく、レビュー対象のコードは変更しません。

## 目的・背景

- 位置、要約、確認可能な根拠、severityを伴う指摘を記録し、文章だけでなく機械可読JSONからゲート判定を導く設計です。READMEは、4プローブは同じモデルを新しいコンテキストで使うと説明し、人間による独立判定ではないこと、ゲート通過が人間の承認・CI・問題がないことの証明ではないことを明記しています。

## 依存関係

- READMEの導入手順はnpxを使い、Node.js 22.20以上を要求します。Pythonインストーラーもあり、READMEのバッジにはPython 3.9以上と記載されています。

## 実行条件

- 対象プロジェクト内でskillを導入し、Claude CodeまたはCodexから実行します。worktreeモードはHEADに対するステージ済み・未ステージ・未追跡の変更、commitsモードは指定したbase..head範囲をレビューします。プローブは同じモデルを新しいコンテキストで実行し、ホストの容量に応じてバッチ実行または直列実行にできます。

対応言語: skillとREADMEは英語・簡体字中国語の版を提供。レビュー対象コードの自然言語対応範囲、および日本語対応はREADME抜粋から確認できない。（出典: https://github.com/kyy-logs/code-review-gate-skill）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- プロジェクト内で `npx -y skills add kyy-logs/code-review-gate-skill --agent codex --skill code-review-gate --yes` を実行して導入します。Claude Codeでは `--agent claude-code` を指定します。導入後、Claude Codeで「Review these changes with code-review-gate.」と依頼するか、`/code-review-gate` を実行します。固定範囲は「Use code-review-gate on commits abc123..def456」の形式で指定できます。

## 変更履歴

- 2026-12-20: 初回登録
