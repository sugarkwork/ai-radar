---
name: "WholeBoard"
genre: "other"
url: "https://github.com/DingoOz/WholeBoard"
repo: "DingoOz/WholeBoard"
license: "GPL-3.0"
stars: 35
language: "Python"
created: "2026-10-21"
updated: "2026-11-28"
forks: 4
open_issues: 10
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 21
size_kb: 40533
archived: false
flags: ["unverified"]
risk_notes: "READMEは開発中と明記し、注文前に人の確認が必要としている。列挙された設計チェックやシミュレーション等の精度・実用性は独立検証していない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/VectorCrossProd/status/2123905283277934604"]
fetched_at: "2026-12-26T05:26:45.619360+00:00"
---

# WholeBoard

## 出来ること

- 自然文で希望する基板を説明し、設計エージェントが要件を確認して、実在するJLCPCB部品とKiCadフットプリントを使った回路図・基板を作成するとREADMEは説明している。TraceMakerによる配置・配線、KiCad DRC、ngspiceシミュレーション、部品・基板・送料の見積もり、FreeCADによる3Dプリント筐体設計にも対応すると記載。ERC、電源予算、部品定格、IPC-2152に基づく配線幅の確認なども列挙されている。各機能の精度・結果は独立検証していない。

## 目的・背景

- 基板の構想から設計確認、製造用データや筐体の作成までを支援する、ローカル実行のAIワークベンチ。READMEは開発中であり、変更や不具合があり得るとしている。

## 依存関係

- インストーラーはPython、KiCad、TraceMaker、FreeCAD、ngspice、KiCadライブラリをセットアップするとREADMEに記載。AIは設定でClaude、OpenAI、Grok、またはOpenAI互換サーバー経由のローカルモデルを指定できる。

## 実行条件

- Linux、macOS、Windowsに対応するとREADMEに記載。ローカルWebアプリとしてサーバーを自分のマシンで実行し、ブラウザーから操作する。Linux/macOSは`./install.sh`、Windowsは`install.bat`を起動し、その後`./run.sh`または`run.bat`を実行する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Linux/macOSでは`./install.sh`、Windowsでは`install.bat`を実行して依存ソフトをセットアップし、`./run.sh`または`run.bat`で起動する。SettingsでAIを設定してから、ツアーまたは「Your first board」チュートリアルに進む。

## 変更履歴

- 2026-12-26: 初回登録
