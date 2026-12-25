---
name: "Creating Oneshot Hero Landing Pages"
genre: "coding-agent"
url: "https://github.com/nroadley/Creating-Oneshot-Hero-Landing-Pages"
repo: "nroadley/Creating-Oneshot-Hero-Landing-Pages"
license: "MIT"
language: "unknown"
created: "2026-08-14"
updated: "2026-08-14"
commit_cadence: "stale"
open_issues: 0
size_kb: 15
archived: false
flags: ["unverified"]
risk_notes: "READMEでは動画生成にGemini APIキーが必要とされていますが、利用料金、利用上限、アカウント条件、モデルの利用可能性はREADMEから確認できません。"
stars: 147
forks: 13
commits_30d: 0
commits_90d: 0
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/RealMarvelX/status/2133415376314683645"]
fetched_at: "2026-12-25T10:13:23.784331+00:00"
---

# Creating Oneshot Hero Landing Pages

## 出来ること

- Antigravity向けスキルとして、動画生成素材を使った動画スクラブ式パララックス・ヒーローのランディングページを計画、設計、構築する手順を提供する。READMEによると、参照画像生成、10秒・16:9のMP4動画生成、400vhの固定表示と動画スクラブを組み合わせたindex.htmlの実装、ローカルプレビュー起動を扱う。

## 目的・背景

- 動画をスクラブして進行に同期する、映像中心のヒーローランディングページを作るための再利用可能なAntigravityスキル。READMEはAntigravityでの利用を推奨しつつ、軽微な調整で他のエージェント環境でも利用できるとしている。

## 依存関係

- README記載の前提はAntigravity（推奨）とGemini APIキー（動画生成に必要）。参照画像生成にはNano Banana（gemini-3.1-flash-image）、動画生成にはgemini-omni-flash-previewを使うと記載されている。

## 実行条件

- スキルをグローバルの ~/.gemini/config/skills/creating-oneshot-landing-pages、またはプロジェクト内の .agents/skills/creating-oneshot-landing-pages に配置する方法と、リポジトリ内のSKILL.mdを直接参照する方法が示されている。動画生成にはGEMINI_API_KEY環境変数を設定する。READMEに記載された手順・機能の実機動作や再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリをグローバルまたはプロジェクト内のスキルディレクトリへ配置する（またはエージェントにリポジトリのSKILL.mdを読むよう指示する）。2. 動画生成を使う場合はGemini APIキーを取得し、GEMINI_API_KEYを設定する。3. `/creating-oneshot-landing-pages <依頼内容>` または自然文でページ作成を依頼する。4. 起動したローカルプレビューでページを確認する。

## 変更履歴

- 2026-12-25: 初回登録
