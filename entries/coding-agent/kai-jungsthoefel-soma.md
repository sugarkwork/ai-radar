---
name: "SOMA"
genre: "coding-agent"
url: "https://github.com/Kai-Jungsthoefel/SOMA"
repo: "Kai-Jungsthoefel/SOMA"
license: "GPL-3.0"
stars: 651
language: "TypeScript"
created: "2026-10-10"
updated: "2026-12-18"
forks: 90
open_issues: 6
commits_30d: 34
commit_cadence: "daily"
commits_90d: 100
size_kb: 20574
archived: false
flags: ["unverified"]
risk_notes: "作者はWindows中心に開発・テストし、LinuxとmacOSでの利用実績は少ないと記載。作者が述べる「very good results」などの評価は独立検証されていない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/hsianghui/status/2131183101367996654"]
fetched_at: "2026-12-27T22:27:22.566871+00:00"
---

# SOMA

## 出来ること

- READMEによると、SOMAはAIエージェントがCadQueryのPythonコードを書き、変更ごとにパラメトリック3Dモデルを再構築してビューアに表示するデスクトップCADアプリ。モデルの確認、計測、ビュー上への描画とエージェントへの修正依頼ができ、STL・3MFなどへエクスポートできる。READMEには断面表示、分解、パラメータ、履歴、部品連携、解析、アニメーション、技術図面なども記載されている。

## 目的・背景

- 作者は、ケース・ブラケット・マウントなどを作りたいメイカー向けに、自然言語やスケッチからエージェントとCADモデルを作成する用途を説明している。SOMA独自のエージェントに加え、対応するCLIエージェントやMCP対応の外部エージェントを使う手順もREADMEにある。

## 依存関係

- READMEでは、配布パッケージにPython、CadQuery、Git、CalculiXが含まれるとしている。SOMA AIの利用にはChatGPTまたはGitHub Copilotのサブスクリプション、あるいは対応APIキーが必要。CLIエージェントを利用する場合は、そのエージェントを別途インストールしてログインしておく必要がある。

## 実行条件

- README記載の配布形式はWindows用インストーラーまたはportable ZIP、Linux用AppImageまたはtar.gz、macOS Apple Silicon用dmg。Linuxはglibc 2.31以上が必要。インストール後のアプリは1 GB超のディスク容量を使う。署名されていないため、WindowsやmacOSでは初回起動時にREADME記載の解除手順が必要になる場合がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick start: 1) SOMAを起動し、Start pageでNew modelを選ぶ。2) SOMA AIにサインインするか、エージェント欄の「+」からローカルのCLIエージェントを起動する。3) 欲しい部品を自然言語で説明し、モデルの再構築結果を確認する。4) 部品を選択・計測したりビューに描画したりして修正を依頼し、完成後にメニューからSTLや3MFなどへエクスポートする。

## 変更履歴

- 2026-12-27: 初回登録
