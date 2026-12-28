---
name: "LiteLoaderCC"
genre: "other"
url: "https://github.com/LiteLoaderCC/LiteloaderCC"
repo: "LiteLoaderCC/LiteloaderCC"
license: "unknown"
stars: 1307
language: "JavaScript"
created: "2026-12-23"
updated: "2026-12-28"
forks: 171
open_issues: 2
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 68594
archived: false
flags: ["unverified"]
risk_notes: "READMEが述べるClaude Desktopのデータ収集項目・報告内容は作者による調査主張であり、ここでは独立確認していない。READMEはWindowsおよびApple Silicon搭載Macを案内するが、対応するアプリ版や各環境での動作条件の詳細は不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/studio_yebisu/status/2137349136320229473"]
fetched_at: "2026-12-28T05:05:33.178432+00:00"
---

# LiteLoaderCC

## 出来ること

- READMEによると、Claude Desktopにプラグインを導入し、プラグインの表示・管理・更新確認を行う。内蔵のAnti Checkはデバイス検査項目と本機で取得した値を表示する。Network InspectorやDevTools on F12などのプラグインも紹介されている。

## 目的・背景

- 作者は、Claudeアカウント停止を受けてClaude Desktop向けのプラグインフレームワークと検査項目表示プラグインを作成したと説明している。README内のデータ収集に関する記述は作者の調査報告であり、独立検証はしていない。

## 依存関係

- READMEの概要には依存関係の一覧はない。

## 実行条件

- READMEはWindowsおよびApple Silicon搭載Mac向けの最新版を案内している。インストーラーはローカルアプリのファイルを変更する。Windows版は未署名、macOS版はad hoc署名でApple公証なし。プラグインはメインプロセス権限を持つとREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：1) Claudeログイン画面または設定からLiteLoaderCCパネルを開く。2) Anti Checkを選び、本機で取得した検査項目と値を確認する（サーバー受信記録ではない）。3) LiteLoaderCCパネルでプラグインを管理し、追加・更新・無効化後はClaudeを完全終了して再起動する。インストール前にREADMEのリスク説明を確認する。

## 変更履歴

- 2026-12-28: 初回登録
