---
name: "ComfyUI Lighting Prompt Palette"
genre: "prompt-design"
url: "https://github.com/palealloy2999-prog/ComfyUI-Lighting-Prompt-Palette"
repo: "palealloy2999-prog/ComfyUI-Lighting-Prompt-Palette"
license: "MIT"
stars: 1
language: "JavaScript"
created: "2026-10-23"
updated: "2026-10-23"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 4
size_kb: 523
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/palealloy/status/2125058629418332407"]
fetched_at: "2026-11-24T07:31:51.211995+00:00"
---

# ComfyUI Lighting Prompt Palette

> 出典の確認日時: 2026-11-24 07:31 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- ComfyUIの「PALEALLOY / Prompt → Lighting Prompt Palette」ノードで、照明関連の項目を一覧から選び、英語のプロンプト文字列を生成する。55項目を5カテゴリに収録し、各項目にサムネイルと英語・日本語ラベルがある。選択値はクリック順に小文字化してカンマ区切りで連結され、同一タグは重複しない。サムネイルは用語の説明用で、タグが画像モデルに与える影響やレンダラー設定を保証するものではない。

## 目的・背景

- 照明や光学効果、レンダリング関連の語句を視覚的に選択し、画像生成などに使うプロンプト文字列を作るためのComfyUIカスタムノード。

## 依存関係

- ComfyUIのcustom_nodesに配置して使用する。READMEには追加の依存パッケージの記載はない。

## 実行条件

- ComfyUIを再起動し、ブラウザーをCtrl+F5で更新する。既定の項目説明は日本語。英語表示にするには、同梱のlanguage/en/lighting.jsonをweb/lighting.jsonへコピーして再起動・更新する手順が記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ComfyUIフォルダーの親ディレクトリーからcustom_nodesへ移動し、README記載のgit cloneコマンドでリポジトリーを配置する。ComfyUIを再起動してブラウザーをCtrl+F5で更新し、ノード一覧から「PALEALLOY / Prompt → Lighting Prompt Palette」を追加する。項目をクリックして選び、出力のprompt (STRING)をテキスト入力へ接続する。

## 変更履歴

- 2026-12-05: 初回登録
