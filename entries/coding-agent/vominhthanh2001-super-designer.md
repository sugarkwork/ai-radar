---
name: "Super-Designer"
genre: "coding-agent"
url: "https://github.com/vominhthanh2001/super-designer"
repo: "vominhthanh2001/super-designer"
license: "MIT"
stars: 5
language: "Python"
created: "2026-12-25"
updated: "2026-12-27"
forks: 0
open_issues: 0
commits_30d: 29
commit_cadence: "daily"
commits_90d: 29
size_kb: 100149
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: X投稿は盲审を最大5回とする一方、READMEはレビュアー1つ、確認は最大2回と記載。 READMEの作例では初版で14件の不具合が見つかり、2回の確認後に解消したと作者が報告しています。これは独立した動作確認ではありません。X投稿の「20個の細部」「最大5回の盲审」は、README記載の仕様（レビュー担当1つ、確認は最大2回）と異なるためREADMEの記載を採用しています。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/CY160909/status/2137393350508433471"]
fetched_at: "2026-12-28T22:48:42.095694+00:00"
---

# Super-Designer

## 出来ること

- 1文の指示から題材に合わせたウェブサイトを作る設計スキルです。READMEは、既成の配色・フォント・レイアウト集を使わず題材固有の要素を反映する方針、共通機能用の21 KBキット、単一のレビュアーと最大2回の確認を説明しています。`/super-designer-build`で新規制作、`/super-designer-renew`で既存製品の別ページ作成、`/super-designer-fix`で修正、`/super-designer-review`で変更を加えず確認・報告します。

## 目的・背景

- AIが似通ったデザインを出す問題に対し、題材固有の内容をページ構成に反映させ、既存プロジェクトとの差も確認する設計方針です。X投稿は題材固有の細部の調査や、構造だけを見せる独立レビューを紹介していますが、READMEに記載された手順・仕様を本文の根拠として扱います。

## 依存関係

- READMEのインストール手順では、リポジトリを取得してWindowsは`install.ps1`、macOS/Linuxは`install.sh`を実行します。チェック機能にはPython、Playwright、PlaywrightのWebKitエンジンが必要と記載されています。

## 実行条件

- Claude Code、OpenAI Codex、Google Gemini / Antigravity向け。READMEにはWindows、macOS、Linuxのインストール手順があります。チェック用にPythonとWebKitエンジンを導入します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順でリポジトリを取得し、OSに応じたインストーラーを実行します。チェックを使う場合は`pip install playwright`（macOS/Linuxでは`pip3 install playwright`）と`python -m playwright install webkit`（macOS/Linuxでは`python3 -m playwright install webkit`）を実行します。AIチャットで`/super-designer-build website for a motorbike workshop`のように指示します。チェック用コマンドは`sd help`で確認できます。

## 変更履歴

- 2026-12-28: 初回登録
