---
name: "Everything Game Dev Code"
genre: "agent-framework"
url: "https://github.com/MRCalderon3D/everything-game-dev-code"
repo: "MRCalderon3D/everything-game-dev-code"
license: "MIT"
stars: 123
forks: 17
open_issues: 1
size_kb: 101953
language: "JavaScript"
created: "2026-03-27"
updated: "2026-11-06"
archived: false
commits_30d: 0
commits_90d: 3
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/cutetoxicguy/status/2134582078058479666"]
fetched_at: "2026-12-21T03:30:07.233630+00:00"
---

# Everything Game Dev Code

## 出来ること

- 公式READMEによると、Unity、Unreal Engine、Godot、HTML/JS向けに、ルール、エージェント、コマンド、スキル、コンテキスト、フック、ハーネスアダプターをまとめた、AI支援ゲーム開発用の構成を提供する。例として `/plan`、`/gdd`、`/tdd`、`/scene-bootstrap`、各エンジン向けセットアップコマンドが挙げられている。

## 目的・背景

- 共通のゲーム開発標準をエンジン別の実装規約と分け、複数のコーディングアシスタントで共有できる構成にすることを目指す。これはREADMEに記載されたプロジェクトの目的であり、独立した効果測定ではない。

## 依存関係

- READMEでは、フック設定コマンド `npm run setup:hooks` に Node.js 18 以上が必要とされている。AIアセット生成は任意機能で、既定の fal.ai プロバイダーを使う場合は `FAL_KEY` を環境変数に設定する。

## 実行条件

- READMEのQuickstartは、リポジトリをcloneし、ディレクトリへ移動して `npm run setup:hooks` を実行、その後フォルダーを対応するAIコーディングアシスタントで開く手順。READMEはClaude Code、Cursor、Codex、OpenCode、Kiro、Grok Build、Kiloを利用例として挙げている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEのQuickstartに従い、`git clone https://github.com/MRCalderon3D/everything-game-dev-code.git`、`cd everything-game-dev-code`、`npm run setup:hooks` の順に実行する。続いてフォルダーを対応アシスタントで開き、必要に応じて `/plan` や `/gdd` などのコマンドをチャットで使う。

## 変更履歴

- 2026-12-21: 初回登録
