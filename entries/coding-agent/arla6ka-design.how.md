---
name: "design.how"
genre: "coding-agent"
url: "https://github.com/arla6ka/design.how"
repo: "arla6ka/design.how"
license: "MIT"
stars: 722
language: "TypeScript"
created: "2026-09-28"
updated: "2026-11-18"
forks: 52
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 36
size_kb: 9030
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/CY160909/status/2123209703664533703"]
fetched_at: "2026-12-24T10:14:58.857366+00:00"
---

# design.how

## 出来ること

- コーディングエージェント向けに、デザインシステム構築・移行、トークン対応付け、コンポーネント文書化、画面レビュー、フォント・モーション動画・ロゴ制作のスキルを提供する。Glaze、Lime、Quartz、Sodiumのデザインシステムと、ページに組み込めるビジュアル素材も案内している。

## 目的・背景

- アプリのデザインシステムとビジュアル制作を、エージェントが利用できるスキルやシステムとしてまとめている。READMEでは、design-system-bossが他のスキルを順に実行する構成を説明している。

## 依存関係

- スキルの導入には`npx skills@latest`を使用する。スクリプトにはNode.js 18以降が必要。build-design-systemおよびmigrate-design-systemのスクリーンショット生成にはPlaywrightとChromiumまたはChromeが必要。make-fontにはPython 3.9以降とfonttools、brotli、uharfbuzz、numpy、pillow、Playwrightが必要。make-logoにはPython 3.10以降とnumpy、scipy、scikit-image、pillow、skia-pathops、fonttools、uharfbuzz、resvg-py、potrace、Playwrightが必要とREADMEに記載されている。

## 実行条件

- README記載の導入先はClaude Code、Cursor、Codex、またはAgent Skillsを読み込むエージェント。例として`npx skills@latest add https://design.how`、GitHubからは`npx skills@latest add arla6ka/design.how`を案内している。make-logoのPDF生成にはPlaywright、画像トレースにはPATH上のpotraceが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 対象アプリのリポジトリをエージェントで開き、`npx skills@latest add arla6ka/design.how`でスキルを導入する。READMEの例では、エージェントに「Our UI is a mess, fix it.」と依頼するとdesign-system-bossがプレイブックを選び、他のスキルを順に実行すると説明している。

## 変更履歴

- 2026-12-24: 初回登録
