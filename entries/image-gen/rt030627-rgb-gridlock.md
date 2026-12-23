---
name: "GridLock"
genre: "image-gen"
url: "https://github.com/rt030627-rgb/gridlock-"
repo: "rt030627-rgb/gridlock-"
license: "MIT"
stars: 11
language: "Python"
created: "2026-12-16"
updated: "2026-12-23"
forks: 3
open_issues: 0
commits_30d: 71
commit_cadence: "daily"
commits_90d: 71
size_kb: 10316
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された機能・手順の実用性と再現性は独立に確認していない。Windows配布物は署名なしとREADMEに記載されている。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/dextune/status/2135450308104880174"]
fetched_at: "2026-12-23T04:46:10.297049+00:00"
---

# GridLock

## 出来ること

- READMEによると、画像からグリッドを復元してピクセルアートを正規化し、Indexed PNGやGPLパレット、スプライトシートを出力できる。READMEはAseprite用フレームデータ付きのスプライトシート出力にも言及している。

## 目的・背景

- 画像をAsepriteやPixeloramaで編集できるピクセルアートに変換するツールとして紹介されている。READMEはローカル処理・トークン不要と説明している。

## 依存関係

- ソースからStudioとデスクトップアプリを導入する手順は `pip install -e ".[web,app]"`。READMEはPython 3.11以上を掲げ、ComfyUIノードの要件としてNumPyとPillowを挙げている。

## 実行条件

- Windows 10/11 x64とApple Silicon搭載macOS 12以降向けの配布物がREADMEに記載されている。WindowsはWebView2ランタイムが必要。Intel MacとLinuxはソースから実行する案内。ブラウザ版はPyodideを利用し、初回に約25–40 MBをダウンロードすると説明されている。

対応言語: READMEは英語・韓国語・日本語・簡体字中国語の文書を案内している。機能の入力・出力に使える自然言語はREADME抜粋で確認できない。（出典: https://github.com/rt030627-rgb/gridlock-）
日本語対応: READMEの日本語版が案内されているが、画像処理機能における自然言語の日本語対応は該当しない／記載を確認できない。（出典: https://github.com/rt030627-rgb/gridlock-）

## 最短手順

- ソースからは `pip install -e ".[web,app]` の後に `gridlock app` でStudioを起動できる。CLI例は `gridlock snap input.jpg -o output.png`。ComfyUIではリポジトリを `ComfyUI/custom_nodes/gridlock-` にcloneし、ComfyUIを再起動する。READMEの例ではLoadImageのMASKをGridLock Normalizeのmaskへ接続する。

## 変更履歴

- 2026-12-23: 初回登録
