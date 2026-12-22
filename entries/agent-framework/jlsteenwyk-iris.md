---
name: "Iris"
genre: "agent-framework"
url: "https://github.com/JLSteenwyk/iris"
flags: ["unverified"]
risk_notes: "unverified。実用・再現性は未確認。22件の編集可能なプロジェクトとローカルブラウザー検査ツールの詳細、Python 3.12+という最低要件は添付READMEから確認できない。"
repo: "JLSteenwyk/iris"
stars: 207
forks: 6
open_issues: 0
size_kb: 45324
language: "Python"
created: "2026-12-18"
updated: "2026-12-20"
archived: false
license: "MIT"
commits_30d: 14
commits_90d: 14
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/KOF97AI/status/2134846419299422409"]
fetched_at: "2026-12-21T07:24:51.409499+00:00"
---

# Iris

## 出来ること

- Claude CodeとCodex向けの科学可視化スキル集。データからの図版作成、色覚に配慮した図版の改善、図版の批評、印刷幅への配置、投稿ファイルの確認、Graphical Abstract作成などを支援する。READMEによると主スキル1種と専門スキル16種を収録。

## 目的・背景

- 科学図版の作成と確認をエージェントに指示するための手順を再利用する。READMEは作例にプロンプト、ソースファイル、繰り返せる確認方法を含むと説明している。査読時の修正削減効果は未確認。

## 依存関係

- Skills CLI経由ではnpxを使用。作例の再構築に使うPythonとRの依存関係は別途インストールする。READMEはggpubfigsとpypubfigsのテーマに言及している。

## 実行条件

- Claude CodeまたはCodexにスキルを導入する。Claude Codeではプラグイン方式も利用可能。対応OSやPythonの最低バージョンは添付READMEでは不明。MITライセンスはリポジトリの測定情報による。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- プロジェクトで `npx skills@latest add JLSteenwyk/iris` を実行し、利用するアシスタントとスキルを選ぶ。主スキルのみなら `--skill iris` を追加する。直接インストール後、Codexでは `$iris`、Claude Codeでは `/iris` を使ってデータと図版の目的を指定する。色覚への配慮だけなら `--skill colorblind-friendly` を指定できる。

## 変更履歴

- 2026-12-22: 初回登録
