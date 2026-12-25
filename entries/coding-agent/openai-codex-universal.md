---
name: "codex-universal"
genre: "coding-agent"
url: "https://github.com/openai/codex-universal"
flags: ["unverified"]
risk_notes: "README は Codex と完全に同一の環境ではないと明記。実行対象は linux/amd64。ライセンスは取得情報から確定できない。投稿の完全自律化・月額1万ドル削減という主張は README に根拠がない。 GitHub APIでライセンスを確認できていません。"
repo: "openai/codex-universal"
stars: 1113
forks: 278
open_issues: 10
size_kb: 56
language: "Dockerfile"
created: "2025-05-11"
updated: "2026-05-02"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/0xMovez/status/2136121766472827077"]
fetched_at: "2026-12-25T02:09:02.145516+00:00"
---

# codex-universal

## 出来ること

- Codex の setup 環境に近い Docker 環境をローカルで起動し、言語ランタイムを環境変数で指定できる。Python、Node.js、Rust、Go、Swift、Ruby、PHP、Java の対応バージョンが README に掲載されている。

## 目的・背景

- Codex のベースイメージの参照実装として、環境のカスタマイズ、デバッグ、開発を支援する。README によれば Codex の実環境とは完全には一致しない。

## 依存関係

- ローカルの Docker が必要。イメージは ghcr.io/openai/codex-universal:latest。ランタイムに付属するパッケージは README の表を参照。

## 実行条件

- linux/amd64 と linux/arm64 向けにビルドされるが、作者が実行しているのは linux/amd64 のみ。Docker がエミュレーションに対応していれば --platform linux/amd64 を指定できる。arm64 では mise の不具合により Swift のインストールを省略すると説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- docker pull ghcr.io/openai/codex-universal:latest で取得する。README の docker run --rm -it の例に従い、必要な CODEX_ENV_*_VERSION を指定し、現在のディレクトリを /workspace 以下にマウントして起動する。

## 変更履歴

- 2026-12-25: 初回登録
