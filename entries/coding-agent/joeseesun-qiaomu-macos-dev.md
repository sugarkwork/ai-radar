---
name: "qiaomu-macos-dev"
genre: "coding-agent"
url: "https://github.com/joeseesun/qiaomu-macos-dev"
repo: "joeseesun/qiaomu-macos-dev"
license: "MIT"
stars: 18
language: "Swift"
created: "2026-11-04"
updated: "2026-11-17"
forks: 2
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 4
size_kb: 6877
archived: false
flags: []
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/shenxiankk/status/2125108402078835080"]
fetched_at: "2026-12-27T22:37:54.857153+00:00"
---

# qiaomu-macos-dev

## 出来ること

- macOS向けのメニューバーアプリまたはウィンドウアプリを作るAgent Skill。SwiftPMのひな形、Lucideを使ったアイコン作成、設定・About画面、Sparkleによる自動更新、GitHub Releaseを使った配布、署名・公証・DMG作成、Tauriアプリ向けの手順やトラブル事例をREADMEが紹介している。これらはREADMEに記載された機能・内容で、個別の生成結果を独立に確認したものではない。

## 目的・背景

- 作者は、macOSアプリの見た目、設定画面、署名、公証、自動更新など、アプリを配布可能な形にする際の課題に対処するため、乔木闪记 Jot の開発で得た経験をSkillとスキャフォールドにまとめたと説明している。

## 依存関係

- README記載の前提は、macOS、Xcode Command Line Tools（Swift 5.9以上、xcrun actool）、Python 3。Icon ComposerアイコンにはXcode 26のactoolが必要と記載。GitHubへの公開・配布にはログイン済みのgh CLI、Developer ID署名や公証には証明書・notarytoolのキーチェーン設定が必要とされる。

## 実行条件

- 導入例は npx skills add joeseesun/qiaomu-macos-dev。READMEには、生成器を使ったSwiftPMアプリ作成、build.shとselftestの実行、公証を省略したDMG作成例、トラブルシューティングがある。リポジトリのMITライセンスについて、READMEは生成AppテンプレートもMITとし、Resources/About内のQRコード画像は対象外と説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. macOSにXcode Command Line ToolsとPython 3を用意する。2. `npx skills add joeseesun/qiaomu-macos-dev` でSkillを導入する。3. アプリの目的を自然文で指示するか、READMEの `scripts/new_app.py` 例にならって `--dir`、`--name`、`--bundle-id`、`--kind` などを指定してひな形を作る。4. 生成先で `./scripts/sparkle-key.sh`、`./build.sh`、アプリの `--selftest` を実行する。署名・公証・GitHub公開にはREADME記載の追加条件がある。

## 変更履歴

- 2026-12-27: 初回登録
