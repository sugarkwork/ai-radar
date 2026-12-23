---
name: "mobile-agent-testers"
genre: "eval"
url: "https://github.com/pierridotite/mobile-agent-testers"
repo: "pierridotite/mobile-agent-testers"
stars: 5255
forks: 637
open_issues: 13
size_kb: 56990
language: "Python"
created: "2026-11-16"
updated: "2026-12-23"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/Manorgw/status/2135552973803548836"]
fetched_at: "2026-12-23T10:03:29.273828+00:00"
---

# mobile-agent-testers

## 出来ること

- Claude CodeのエージェントをGitHub Actions上のAndroidエミュレーターやiOS Simulatorで並列実行する。端末や文字サイズ、表示言語などのペルソナに沿ってアプリを操作し、スクリーンショット付きの不具合報告を生成する。作者はLocalSendなどでの実行例を公開している。報告には誤りが含まれる場合があり、網羅性は保証されない。

## 目的・背景

- 画面サイズや利用者の条件によって現れる操作・レイアウト上の問題を探索する。決済・ログイン・データ整合性のE2Eテストの代替にはならず、READMEは非決定的な実行として非ブロッキング運用を推奨している。

## 依存関係

- Claude Code、GitHub Actions、GitHub CLI（gh）を使用する。Android側ではadbを使用する。READMEのセットアップにはClaudeトークンと暗号鍵の設定が含まれる。

## 実行条件

- AndroidとiOSのシミュレーターをGitHub Actionsで使用する。READMEはFlutter、React Native、Expo、ネイティブKotlin・Swift、Kotlin Multiplatform、Capacitor、.NET MAUIを対象として挙げる。Windows用セットアップは .\setup.ps1。公開リポジトリのランナーは無料と説明され、非公開ではmacOS時間の換算倍率に注意が必要。モデル利用料またはClaude契約枠も消費する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `gh repo create my-testers --public --template pierridotite/mobile-agent-testers --clone` でテンプレートを複製する。
2. `cd my-testers` の後、`./setup.sh` を実行する。Windowsでは ` .\setup.ps1` を使用する。
3. `gh workflow run agent-testers.yml` でデモを起動する。
4. 実行IDを指定して `bash scripts/collect.sh <run id>` を実行し、復号された `runs/<id>/SUMMARY.md` を確認する。
5. 自分のアプリでは `gh workflow run agent-testers.yml -f source_repo=you/app -f app_id=com.you.app -f android_personas=anna,malik -f ios_personas=clara,jonas` を使用する。

## 変更履歴

- 2026-12-23: 初回登録
