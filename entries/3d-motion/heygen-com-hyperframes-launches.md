---
name: "HyperFrames Launches"
genre: "3d-motion"
url: "https://github.com/heygen-com/hyperframes-launches"
repo: "heygen-com/hyperframes-launches"
license: "Apache-2.0"
flags: ["unverified"]
risk_notes: "Apache-2.0はHeyGen作成の対象ソース等に適用される。同梱メディア、フォント、ブランド素材には別途利用条件があり、再配布には差し替えや許諾が必要な場合がある。"
stars: 776
forks: 85
open_issues: 2
size_kb: 2249
language: "HTML"
created: "2026-04-22"
updated: "2026-10-04"
archived: false
commits_30d: 0
commits_90d: 7
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/okapi_fukugyo/status/2134442597364228376"]
fetched_at: "2026-12-21T13:52:43.960017+00:00"
---

# HyperFrames Launches

## 出来ること

- HeyGenのローンチ動画の構成をブラウザまたはHyperFrames CLIでプレビュー、レンダリング、改変できる。再ブランド化用テンプレートも収録されている。

## 目的・背景

- 公開済みローンチ動画の制作ソースを参照し、構成や演出を再利用するためのリポジトリ。各サブディレクトリに独立したHyperFrames構成が置かれている。

## 依存関係

- 素材取得にはGit LFS、CLIでのプレビューとレンダリングにはHyperFrames CLIを使用する。HTML、CSS、JS、JSON、Markdownは通常のテキストとして管理される。

## 実行条件

- 各プロジェクトのindex.htmlをブラウザで開ける。CLIの導入条件はREADMEに記載がなく、リンク先のCLI資料を参照する。素材が必要な場合はGit LFSで取得する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Git LFSをインストールし、git lfs installを実行する。
2. git clone https://github.com/heygen-com/hyperframes-launches.git を実行する。
3. cd hyperframes-launches を実行する。LFS未取得なら git lfs pull を実行する。
4. cd hyperframes-launch を実行する。
5. hyperframes preview で確認し、hyperframes render でMP4を書き出す。

## 変更履歴

- 2026-12-22: 初回登録
