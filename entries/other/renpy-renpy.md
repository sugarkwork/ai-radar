---
name: "Ren'Py Visual Novel Engine"
genre: "other"
url: "https://github.com/renpy/renpy"
repo: "renpy/renpy"
license: "unknown"
stars: 7177
language: "Ren'Py"
created: "2012-06-28"
updated: "2026-12-24"
forks: 983
open_issues: 299
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 236104
archived: false
flags: ["unverified"]
risk_notes: "投稿の「コードを一行も知らなくてよい」という主張はREADMEで確認できない。READMEにある手順はRen'Py本体の開発向けで、一般利用者がゲームを作る手順やコード不要の制作方法はこの資料から確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/0xclayo/status/2135707074554204225"]
fetched_at: "2026-12-24T17:36:53.468599+00:00"
---

# Ren'Py Visual Novel Engine

## 出来ること

- Ren'Pyはビジュアルノベルおよび類似形式のゲーム制作を支援するエンジン。READMEは、開発版のチェックアウト、依存関係の導入、モジュールのコンパイルと実行に関する手順を案内している。

## 目的・背景

- READMEによると、Ren'Pyの目的はビジュアルノベルなどのゲームを通じて人間の創作を支援すること。開発への変更は、変更内容と影響範囲、著作権上の影響を理解した人間が作成する必要があるとしている。

## 依存関係

- 開発用モジュールのビルドにはPython関連の依存モジュールが必要。READMEはUbuntu/Debian向けのシステムパッケージ例と、uvによる依存関係の導入例を示す。ドキュメントのビルドにはRen'PyとSphinx関連パッケージが必要。

## 実行条件

- 開発スクリプトはLinux、macOS、Windowsで動作するとREADMEに記載。Windowsではllvm-mingwと対象ブランチに合ったwindevアーカイブを用意し、PowerShellからrun.ps1を実行する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の開発手順: 1) 最新nightlyを取得して展開する。2) リポジトリ内で `./after_checkout.sh <path-to-nightly>` を実行する。3) Linux/macOSでは `./run.sh`、Windowsでは必要なllvm-mingwとwindevを準備して `./run.ps1` を実行する。これは本体開発用の手順であり、一般利用者向けのゲーム制作手順ではない。

## 変更履歴

- 2026-12-24: 初回登録
