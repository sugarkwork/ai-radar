---
name: "Game Assets Maker Skills"
genre: "coding-agent"
url: "https://github.com/hyhy111/gam-skills"
flags: ["unverified"]
risk_notes: "背景除去・抽出・整列・裁剪は別配布のGAMデスクトップアプリが担当する。背景除去は均一な明緑色向けに最適化され、近似色の主体も除去される可能性がある。オンライン生成は選択サービスの課金条件に従う。"
repo: "hyhy111/gam-skills"
stars: 47
forks: 7
open_issues: 0
size_kb: 843
language: "Python"
created: "2026-10-16"
updated: "2026-12-18"
archived: false
license: "MIT"
commits_30d: 6
commits_90d: 11
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Maxdkhye/status/2134504167377096777"]
fetched_at: "2026-12-21T09:48:59.061682+00:00"
---

# Game Assets Maker Skills

## 出来ること

- キャラクター画像・動作のプロンプト作成、制作工程の案内、GAM操作、Godot 4へのPNG連番・裁剪オフセット・音声の取り込みを支援する6つのAgent Skills。

## 目的・背景

- 既存の画像・動画・PNG連番からゲーム用アニメーション素材を制作する工程をAgent経由で案内する。READMEによると、裁剪オフセットを保持して位置ずれを抑え、Godot用アニメーション設定とプレビューシーンを生成する。

## 依存関係

- インストールにNode.js/npmが必要。GAM操作には起動中のGAMとローカルファイル・コマンドへのアクセス許可が必要。Godot出力にはPython 3.10以上、素材ディレクトリ、Godot 4プロジェクトが必要。出力スクリプトはPython標準ライブラリのみを使用するとの記載。

## 実行条件

- READMEではmacOSとWindowsのCLI入口を記載。プロンプト作成だけならGAM起動は不要。初回背景除去時はアプリの案内に従ってモデルを取得する。オンライン生成にはGAMで設定したアカウントまたはカスタムKeyを使用する。草稿作成と生成送信は分離されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Codexでは `npx skills add hyhy111/gam-skills -g -a codex --skill "*"` で導入する。
2. GAM操作が必要なら別配布のGAMをインストールして起動する。
3. 動画のパスを渡し、gam-workflowで背景除去・整列・裁剪の案内を依頼する。
4. gam-exportに素材ディレクトリとGodot 4プロジェクトを指定し、フレーム偏移と既存音声を保持してプレビューを作成するよう依頼する。

## 変更履歴

- 2026-12-22: 初回登録
