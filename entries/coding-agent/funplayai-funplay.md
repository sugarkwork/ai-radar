---
name: "Funplay"
genre: "coding-agent"
url: "https://github.com/FunplayAI/Funplay"
repo: "FunplayAI/Funplay"
license: "MIT"
stars: 13
language: "TypeScript"
created: "2026-04-10"
updated: "2026-07-31"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 8207
archived: false
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2133208024999158202"]
fetched_at: "2026-12-25T19:44:18.544054+00:00"
---

# Funplay

## 出来ること

- ゲーム開発向けのローカル優先ElectronワークスペースとAIエージェント実行環境を提供する。プロジェクトファイルの読み取り・検索・編集、コマンド実行、永続ターミナル、チェックポイント、ログ確認、ブラウザプレビューを扱える。Unity、Cocos Creator、Cocos4/cocos-cli、Godot向けのエンジン連携があり、Web系プロジェクトにはプロジェクト検査とHTMLプレビュー案内を提供する。ゲーム用の画像、UI、テクスチャ、音声、3D、アニメーション関連アセットの生成・管理にも対応するとREADMEに記載されている。

## 目的・背景

- ゲームのアイデアを実際のプロジェクト上で作業可能な形に進めることを目的とし、エージェントが計画、検査、編集、実行確認を行うためのプロジェクト情報やツールをまとめる。

## 依存関係

- 開発時はnpm依存関係を導入する。READMEはbetter-sqlite3のABIをNodeまたはElectronに合わせる必要があると説明している。エンジン連携には各エンジンやブリッジ/MCPサーバーが関係し、AIプロバイダーは別途設定する。

## 実行条件

- Electronデスクトップアプリ。READMEにはElectron 41+、React 19、TypeScriptと記載。開発起動手順はnpm install、npm run devで、初回起動後にAIプロバイダーを設定してプロジェクトを作成または読み込む。各エンジン連携の利用には対応エンジンやブリッジの設定が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 開発起動はnpm installの後にnpm run dev。初回起動後、Application SettingsでAIプロバイダーを追加し、プロジェクトを作成または読み込み、Generic、Unity、Cocos、Godotからワークフローを選ぶ。エンジンプロジェクトではオンボーディング項目を完了してエンジンブリッジ/MCPサーバーを接続する。

## 変更履歴

- 2026-12-25: 初回登録
