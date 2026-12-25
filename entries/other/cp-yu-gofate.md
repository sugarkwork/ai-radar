---
name: "goFate!"
genre: "other"
url: "https://github.com/cp-yu/goFate-"
flags: ["unverified"]
risk_notes: "成功率はゲーム内の判断値。現実の人生の成功確率を予測する精度は未確認。実際のJev/LLM利用料金はREADMEに記載がない。"
repo: "cp-yu/goFate-"
stars: 1
forks: 0
open_issues: 0
size_kb: 1551
language: "TypeScript"
created: "2026-12-07"
updated: "2026-12-07"
archived: false
license: "MIT"
commits_30d: 3
commits_90d: 47
commit_cadence: "monthly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/GitTrend0x/status/2133555451505648075"]
fetched_at: "2026-12-25T04:25:20.198740+00:00"
---

# goFate!

## 出来ること

- 約10分の人生シミュレーションをブラウザで遊べる。Jevが7段階の評価から成功率を算出し、ルールと乱数で結果を決める。LLMは文章生成を担当する。

## 目的・背景

- 作者は、プレイヤーの介入に沿って後続の出来事をつなぐため、次の3年の出来事候補を生成する設計を説明している。乱数は局面のシードで決まり、再試行しても結果は変わらない。

## 依存関係

- Node.js 22.21以降。Jev判断用のTypeSafe API設定と、OpenAI Chat Completions互換のLLM API設定が必要。開発・テストにはVite、Vitest、Playwrightを使用する。

## 実行条件

- 既定の待受先は127.0.0.1:3000。APIキーはサーバー側の環境変数またはプロジェクト直下の.envで設定する。LAN公開にはHOST=0.0.0.0を明示する。公開時はアカウント認証がなく、リンクを知る人が局面を進められる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 22.21以降を用意し、npm installを実行する。TYPE_SAFE_API_KEYとLLM_API_KEY、LLM_BASE_URL、LLM_MODELを設定し、npm run devで起動する。配布用ビルドはnpm run build後にnpm startで起動する。

## 変更履歴

- 2026-12-25: 初回登録
