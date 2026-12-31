---
name: "apple-design-resources-mcp"
genre: "mcp-server"
url: "https://github.com/vlikcc/apple-design-resources-mcp"
repo: "vlikcc/apple-design-resources-mcp"
license: "MIT"
stars: 1
language: "Python"
created: "2026-12-30"
updated: "2026-12-30"
forks: 0
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 20
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能・手順は独立実測していない。Apple素材の利用条件はApple側のライセンス条件に従うが、個別素材の条件はこのREADMEでは確認できない。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/CY160909/status/2138357306349740417"]
fetched_at: "2026-12-31T13:24:53.632370+00:00"
---

# apple-design-resources-mcp

## 出来ること

- Apple Design Resourcesの公開ページを読み、UIキット、テンプレート、グリフ、フォント、SF Symbols、Icon Composer、製品フレームなどをセクション・バージョン・タイトル・リンク付きで構造化して返す。全件取得、セクション一覧、キーワード・セクション・形式による検索、直接ダウンロードリンクのサイズと最終更新日の取得に対応する。MCPリソース `apple-design://resources` も提供する。READMEによると、Figma・Sketchリンク先の中身は読み取らず、リンクのみ返す。

## 目的・背景

- Appleの公式デザイン素材を探し、プラットフォームやバージョン、ファイル形式に応じた公開リソースへのリンクを見つけるためのMCPサーバー。Appleとは無関係の第三者プロジェクトで、公開ページの情報を読む。

## 依存関係

- READMEに記載された実行方法では `uv` / `uvx` を使用する。

## 実行条件

- Claude DesktopまたはClaude CodeのMCP設定例がREADMEにある。ローカル実行ではリポジトリをcloneして `uv run apple-design-resources-mcp --dump markdown` を実行する。READMEにはOSやPythonの対応バージョンは明記されていない。ページ取得に失敗した場合は、最後に成功したキャッシュを警告付きで返す。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内に従い、`uvx --from git+https://github.com/vlikcc/apple-design-resources-mcp apple-design-resources-mcp --dump markdown` で起動確認し、Claude DesktopまたはClaude CodeのMCP設定に同じ `uvx` 呼び出しを登録して再起動する。

## 変更履歴

- 2026-12-31: 初回登録
