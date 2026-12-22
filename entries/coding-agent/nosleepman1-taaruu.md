---
name: "Taaruu"
genre: "coding-agent"
url: "https://github.com/nosleepman1/taaruu"
repo: "nosleepman1/taaruu"
license: "MIT"
stars: 1
language: "JavaScript"
created: "2026-12-14"
updated: "2026-12-20"
forks: 0
open_issues: 0
commits_30d: 25
commit_cadence: "daily"
commits_90d: 25
size_kb: 829
archived: false
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/GitTrend0x/status/2134250010325750160"]
fetched_at: "2026-12-21T23:17:34.504290+00:00"
---

# Taaruu

## 出来ること

- 公式READMEでは、AntigravityとClaude Code向けのモジュール式AI開発・デザイン支援スイートと説明されている。常時適用ルール、必要時に読み込む12スキル、6つの専門エージェント、スタック検出や一部コード・UIパターンへの注意喚起を行う3つのフックを含む。React、Next.js App Router、Expo/React Native、Tailwind CSS、shadcn/uiを対象として掲げる。これらはREADME上の機能説明であり、ここでは独立に実証していない。

## 目的・背景

- READMEは、巨大なシステムプロンプトに頼る開発設定で起こりうるモノリシックなファイル、型付けや認証保存の問題、画一的なUIなどを挙げ、ルール・段階的に読み込むスキル・専門エージェント・フックに分けた構成を提示している。問題の発生頻度や導入効果は独立に確認していない。

## 依存関係

- READMEによると、CLI、検出、doctor、scaffolder、CIスクリプトはNode.js製で、外部npm依存なしと説明されている。実行環境の詳細なバージョン条件は提示されたREADME本文では確認できない。

## 実行条件

- READMEはmacOS/Linux向けシェルインストーラー、Windows PowerShell向けインストーラー、Claude Codeのプラグインマーケットプレイス、npm経由の利用を案内している。CLI例には `npx taaruu doctor .`、`npx taaruu init --dest .`、および `taaruu scaffold` コマンドがある。READMEにはインストーラーをパイプしてシェルで実行する例もある。各環境での実行結果は独立に確認していない。

対応言語: READMEが明示する対象はReact、Next.js App Router、Expo/React Native、Tailwind CSS、shadcn/uiの開発スタック。自然言語入力・出力の対応言語は記載なし。（出典: https://github.com/nosleepman1/taaruu）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のnpm経由の例では、プロジェクトを診断する場合は `npx taaruu doctor .`、ルール等を配置する場合は `npx taaruu init --dest .` を実行する。グローバルCLIを使う例は `npm install -g taaruu`。初期化やスキャフォールドが実際に成功するかは独立に検証していない。

## 変更履歴

- 2026-12-22: 初回登録
