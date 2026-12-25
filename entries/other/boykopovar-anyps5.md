---
name: "AnyPS5"
genre: "other"
url: "https://github.com/boykopovar/AnyPS5"
flags: ["unverified"]
risk_notes: "ゲームごとの互換性・動作状況はREADMEからは確定できない。READMEが案内するゲーム別報告を参照。"
repo: "boykopovar/AnyPS5"
stars: 64048
forks: 6220
open_issues: 957
size_kb: 480865
language: "C++"
created: "2026-08-03"
updated: "2026-12-25"
archived: false
license: "GPL-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/fhwofjow51260/status/2123766371779846387"]
fetched_at: "2026-12-25T23:44:09.327396+00:00"
---

# AnyPS5

## 出来ること

- 実行ファイルをLinuxまたはWindows向けに移植するツール。READMEによると、リリンカーが実行ファイルを対象OSのネイティブ形式へ変換し、動的リンク用のシステムPRXライブラリ実装を含む。エミュレーションや別ランタイムプロセスを使わないと説明されている。SDL対応コントローラーと、設定ファイルによるキーボード・マウス操作にも対応すると記載。

## 目的・背景

- READMEは相互運用性、研究、保存、互換性を目的として挙げている。著作権のあるソフトウェア、ファームウェア、暗号鍵、プロプライエタリなライブラリは同梱・配布・要求しないと説明している。

## 依存関係

- READMEには、付属の診断ツールを使う条件としてPython 3.10以降を記載。診断GUIのみTkinterとディスプレイが必要。これは診断ツールの条件であり、AnyPS5本体のビルド依存関係はこのREADME本文から確認できない。

## 実行条件

- リリンカーのみのビルドはmacOS（Apple siliconを含む）でも動作するとREADMEに記載。ゲームごとの互換性状況とテスト報告は、GitHub DiscussionsのGame bring-upおよびanyps5.ggに案内されている。READMEには全ゲームの動作保証は記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載の診断サンプルを使う場合は、リポジトリのルートで `python tools/diagnostics.py summary docs/run-report-fixtures/stop-missing-function.json --json` を実行する。サンプルは最初のフレーム前に中断した記録と説明されており、AnyPS5のビルドやゲーム実行は不要。

## 変更履歴

- 2026-12-25: 初回登録
