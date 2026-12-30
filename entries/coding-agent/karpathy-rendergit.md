---
name: "rendergit"
genre: "coding-agent"
url: "https://github.com/karpathy/rendergit"
repo: "karpathy/rendergit"
license: "unknown"
stars: 2558
language: "Python"
created: "2025-08-20"
updated: "2025-08-21"
forks: 279
open_issues: 16
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 10
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/RealMarvelX/status/2138123665031971287"]
fetched_at: "2026-12-30T06:00:15.533377+00:00"
---

# rendergit

## 出来ること

- GitHubリポジトリを静的HTML 1ページにまとめ、コードの構文ハイライト、README・ドキュメントのMarkdown表示、ディレクトリツリー、ファイル一覧のサイドバーを提供する。Human Viewで閲覧し、LLM Viewではコードベース全体をCXMLテキストとしてコピーできる。バイナリや大きすぎるファイルは除外するとREADMEに記載。

## 目的・背景

- 複雑なファイル階層をクリックして回らず、リポジトリのコードを1ページで閲覧・検索できるようにするユーティリティ。作者は自身が継続利用しているため公開したと説明し、保守・サポートを特に予定していないとしている。

## 依存関係

- READMEで明記されている依存要素は、コードの構文ハイライトに使うPygments。その他の依存関係はREADMEに記載なし。

## 実行条件

- READMEの手順ではuvによるツールインストール、またはGit clone後のpip install -e .で導入し、rendergitにGitHubリポジトリのURLを渡して実行する。対象リポジトリを一時ディレクトリにcloneし、一時HTMLを生成してブラウザーで開く。OSやPythonの対応バージョンはREADMEに記載なし。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例: `uv tool install git+https://github.com/karpathy/rendergit` の後、`rendergit https://github.com/karpathy/nanogpt` を実行する。

## 変更履歴

- 2026-12-30: 初回登録
