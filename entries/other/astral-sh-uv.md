---
name: "uv"
genre: "other"
url: "https://github.com/astral-sh/uv"
repo: "astral-sh/uv"
license: "Apache-2.0"
stars: 93755
language: "Rust"
created: "2023-10-02"
updated: "2026-12-24"
forks: 3964
open_issues: 3163
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 241540
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/GitTrend0x/status/2123212253692387502"]
fetched_at: "2026-12-24T13:31:19.212172+00:00"
---

# uv

## 出来ること

- uvはPythonのパッケージとプロジェクトを管理するツールです。READMEでは、プロジェクト依存関係とロックファイルの管理、単一ファイルスクリプトの依存関係管理と実行、Pythonバージョン管理、Pythonパッケージで提供されるCLIツールの実行・インストール、pip互換インターフェースを紹介しています。READMEはpipより「10-100x faster」としていますが、これはREADME上の主張であり、この候補の独立計測結果ではありません。

## 目的・背景

- READMEは、pip、pip-tools、pipx、poetry、pyenv、twine、virtualenvなどを置き換える単一ツールとしてuvを説明しています。依存関係の重複を減らすグローバルキャッシュや、ワークスペース、ユニバーサルロックファイルも機能として挙げています。

## 依存関係

- READMEのインストール手順では、RustやPythonを事前に用意せず、スタンドアロンインストーラーから導入できると説明しています。PyPI経由ではpipまたはpipxでインストールできます。

## 実行条件

- READMEはmacOS、Linux、Windowsをサポート対象として記載しています。導入方法として、macOS/Linux向けシェルスクリプト、Windows向けPowerShellスクリプト、pip、pipxを例示しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- プロジェクト管理の例では、`uv init example`で初期化し、`cd example`の後に`uv add ruff`で依存関係を追加、`uv run ruff check`で実行します。単一ファイルスクリプトでは、`uv add --script example.py requests`で依存関係を宣言し、`uv run example.py`で実行する例があります。

## 変更履歴

- 2026-12-24: 初回登録
