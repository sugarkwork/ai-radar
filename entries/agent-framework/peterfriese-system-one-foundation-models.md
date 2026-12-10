---
name: "System One for Apple Foundation Models"
genre: "agent-framework"
url: "https://github.com/peterfriese/system-one-foundation-models"
repo: "peterfriese/system-one-foundation-models"
license: "Apache-2.0"
stars: 132
language: "Swift"
created: "2026-09-21"
updated: "2026-11-29"
forks: 4
open_issues: 3
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 36
size_kb: 7652
archived: false
flags: ["low-quality", "unverified"]
risk_notes: "READMEは「zero hallucinations」「zero output token billing」など強い効果・料金の主張をしていますが、今回確認できた資料はREADMEのみで、裏付けは確認できません。これらはREADME記載の主張として扱います。 READMEに記載された対応バックエンド、モデル名、API、料金、レイテンシ、効果は独立に確認していません。利用前に対象のAPI・モデル・料金・利用条件を確認してください。"
type: "repo"
added: "2026-12-10"
first_seen: "2026-12-10"
sources: ["https://x.com/GitTrend0x/status/2130656319111671880"]
fetched_at: "2026-12-10T12:27:47.365551+00:00"
---

# System One for Apple Foundation Models

## 出来ること

- READMEによると、Swift 6でApple Foundation Modelsの`LanguageModel`、`LanguageModelExecutor`、`@Generable`とSystem One decision modelsをつなぐブリッジです。READMEはオンデバイスCore ML、セルフホストHTTP、Cloudflare Clef、OpenAI Decisions、Gemini Decisions、TypeSafe Jevの各バックエンドを挙げています。対応状況や記載された効果は独立確認していません。

## 目的・背景

- READMEは、テキスト生成モデルを使った構造化判断では制約付き生成やプロンプト・解析の工程が必要になると説明し、typed questionsを状態に対して評価するdecision modelsをApple Foundation Modelsから利用する目的を示しています。これはREADMEの説明です。

## 依存関係

- READMEに記載された依存導入例はSwift Package Managerです。追加するバックエンドによりCore MLや各サービスのクライアントが関係します。個別の依存関係の実態は確認していません。

## 実行条件

- READMEのバッジはSwift 6.0、Xcode 27.0以降、iOS 27.0以降、macOS 27.0以降を掲げています。実行環境での動作は未確認です。クラウドAPIキーをモバイルアプリに埋め込まないよう、READMEは警告しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: `Package.swift`のdependenciesに`.package(url: "https://github.com/peterfriese/system-one-foundation-models.git", from: "0.5.0")`を追加します。READMEはSwift 6.1 Package Traitsを使う例も示し、オンデバイスのみなら`traits: ["OnDevice"]`、リモートのみなら`traits: ["Remote"]`を指定しています。手順の出典は公式READMEで、実用・再現性は未確認です。

## 変更履歴

- 2026-12-10: 初回登録
