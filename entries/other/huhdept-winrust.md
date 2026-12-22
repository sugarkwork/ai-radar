---
name: "WinRust"
genre: "other"
url: "https://github.com/HuhDept/WinRust"
repo: "HuhDept/WinRust"
license: "Apache-2.0"
stars: 7683
language: "Rust"
created: "2026-11-17"
updated: "2026-12-21"
forks: 552
open_issues: 63
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 11499
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: GitHub APIのライセンス表示はApache-2.0だが、READMEのライセンスバッジはMIT | Apache-2.0としている。実際の適用条件は提供された資料だけでは確定できない。 READMEは未署名exeによるSmartScreen警告、Windows Searchの無効化、タスクバーの非表示、Explorerをシェルとして停止する可能性を明記し、予備機またはVMでの試用を勧めている。ライセンスはGitHub APIのApache-2.0表示に対し、READMEのバッジがMIT | Apache-2.0としており、対象版の実際の適用条件はここで確認できた資料だけでは確定できない。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/fhwofjow51260/status/2134258812882469195"]
fetched_at: "2026-12-21T21:17:19.573025+00:00"
---

# WinRust

## 出来ること

- 公式READMEは、Rust製のタスクバー、ファイル検索、Explorer、Task Managerなどを掲げ、設定、メモ帳、電卓、ディスク分析、画像ビューア等もインストーラーの選択肢として説明している。README記載の機能・性能の主張であり、ここでは独立検証していない。

## 目的・背景

- 作者は、Windowsの機能をRust製の小さなネイティブプログラムで置き換え、軽量化や高速化を目指すと説明している。速度・メモリ数値もREADME内の作者側の主張。

## 依存関係

- READMEは.NETとElectronを使わないと説明している。その他の依存関係は、提供されたREADME本文から確認できない。

## 実行条件

- READMEはWindows 10/11 x64を対象として表示し、インストール時は管理者として実行する手順を案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: GitHub ReleasesからWinRust.exeを取得し、管理者として実行する。Recommendedを選んでInstallを押すと、ディスク分析、画像ビューア、Settingsを導入する。Choose yourselfではコンポーネントを選択できる。インストールせず15分試す選択肢もREADMEに記載されている。

## 変更履歴

- 2026-12-22: 初回登録
