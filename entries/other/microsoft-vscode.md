---
name: "Visual Studio Code (Code - OSS)"
genre: "other"
url: "https://github.com/microsoft/vscode"
repo: "microsoft/vscode"
flags: ["unverified"]
risk_notes: "Code - OSS は MIT。Microsoft 配布版の Visual Studio Code は独自の製品ライセンス。投稿の Codex 連携について具体的な設定は README に記載なし。"
stars: 194614
forks: 43474
open_issues: 20858
size_kb: 1773813
language: "TypeScript"
created: "2015-09-03"
updated: "2026-12-21"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2134882808057524531"]
fetched_at: "2026-12-21T13:35:31.779053+00:00"
---

# Visual Studio Code (Code - OSS)

## 出来ること

- コードの編集、定義への移動、デバッグ、拡張機能による言語機能の追加。開発用ソースも公開されている。

## 目的・背景

- Microsoft とコミュニティが Visual Studio Code を共同開発するリポジトリ。編集・ビルド・デバッグの開発サイクルを支援する。

## 依存関係

- README は開発コンテナ利用時に VS Code と Docker を使用する手順を案内。全依存パッケージの一覧は添付 README では確認できない。

## 実行条件

- 配布版は Windows、macOS、Linux 向け。開発コンテナでのフルビルドには Docker または Codespaces に 4 コア、RAM 6 GB 以上を推奨（8 GB 推奨）。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ソース開発では Dev Containers 拡張機能を用意し、コマンドパレットで「Dev Containers: Clone Repository in Container Volume...」を選ぶ。Codespaces を使う場合は GitHub Codespaces 拡張機能から「Codespaces: Create New Codespace」を選ぶ。詳細は .devcontainer/README.md を参照。

## 変更履歴

- 2026-12-22: 初回登録
