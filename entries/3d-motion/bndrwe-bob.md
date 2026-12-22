---
name: "Bob"
genre: "3d-motion"
url: "https://github.com/Bndrwe/bob"
flags: ["unverified"]
risk_notes: "unverified。実用性・再現性は未確認。投稿の速度倍率はREADMEの掲載値と異なるため採用しない。READMEの速度比較は作者のベンチマークに基づく。"
repo: "Bndrwe/bob"
stars: 2612
forks: 230
open_issues: 43
size_kb: 32301
language: "Python"
created: "2026-12-18"
updated: "2026-12-21"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/okapi_fukugyo/status/2134849466641551407"]
fetched_at: "2026-12-21T10:12:13.868572+00:00"
---

# Bob

## 出来ること

- 基本形状、穴あけ、ブーリアン演算、変形、材質設定、照明、レンダリングをスクリプトで指定できる。閉じた形状か、境界や非多様体の辺があるか、部品同士が接触寸前かなどを報告する。GLB・STL・OBJのモデル、PNG画像、GIF・動画を出力できるとREADMEは説明している。

## 目的・背景

- AIエージェントが短いスクリプトを生成し、検査結果を読んで修正する用途を想定した3Dエンジン。手作業での編集には出力したGLBをBlenderなどで開ける。

## 依存関係

- 作者によれば標準配布物は依存関係のない単一の静的バイナリ。WindowsではWSL、macOSではDocker経由の実行を案内している。Apple Silicon向け実験的Metal版をソースから構築する場合はRustとXcode Command Line Toolsが必要。

## 実行条件

- 標準版は64ビットx86 Linux向け。Linuxでは直接実行し、WindowsではWSL、macOSではDockerを利用する。Apple SiliconのDocker経由ではQEMUを使用するとREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに従いLinux/macOSではtools/install.sh、Windows PowerShellではtools/install.ps1を利用して導入する。`bob spec`で構文を確認し、例の`plate.pipe`を用意して`bob eval --json --out plate.glb --render plate.png plate.pipe`を実行する。エージェント経由では欲しい形状と出力形式を自然言語で指定する。

## 変更履歴

- 2026-12-22: 初回登録
