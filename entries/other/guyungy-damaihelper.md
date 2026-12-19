---
name: "DamaiHelper"
genre: "other"
url: "https://github.com/Guyungy/damaihelper"
repo: "Guyungy/damaihelper"
license: "AGPL-3.0"
stars: 6237
language: "HTML"
created: "2023-05-12"
updated: "2026-08-19"
forks: 932
open_issues: 6
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 15138
archived: false
flags: ["unverified"]
risk_notes: "README上の既定動作はdry-runで、実際のチケット取得成功率は保証されていない。実用性や再現性は独立に確認していない。"
type: "repo"
added: "2026-12-19"
first_seen: "2026-12-19"
sources: ["https://x.com/fhwofjow51260/status/2121944918004494573"]
fetched_at: "2026-12-19T01:10:06.528312+00:00"
---

# DamaiHelper

## 出来ること

- READMEによると、Webコンソール、タスク編成とログ表示、CUDA検出、Ultralytics YOLO連携を備える。重みがない場合はmock動作と説明されている。READMEは実際のチケット取得成功を保証していない。

## 目的・背景

- READMEは、設定・タスク編成・ログ返却・AIスライダー連携を行う、学習・連携向けの補助ツールの骨組みとして説明している。

## 依存関係

- README記載: Python 3.10以上。任意でNVIDIA GPUとドライバー、フロントエンドをビルドする場合はNode.js 18以上。技術スタックとして標準ライブラリhttp.server、任意のSelenium、React 18、Ant Design 5、Vite 6、TypeScript、PyTorch、Ultralytics YOLO、OpenCVを挙げる。

## 実行条件

- README記載: Windows 10/11またはmacOS。任意でNVIDIA GPUとドライバーを利用。Python 3.10以上が必要で、フロントエンドのビルドにはNode.js 18以上を使う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の一括起動手順: Windowsでは `win一键运行.bat` を実行。macOS/Linuxでは `chmod +x mac_一键运行.sh` の後に `./mac_一键运行.sh` を実行する。手動の場合は `python tools/install_deps.py`、必要に応じて `cd web-ui && npm install && npm run build && cd ..`、続いて `python web_server.py` を実行する。これらはREADME掲載の手順であり、実用性・再現性は独立に確認していない。

## 変更履歴

- 2026-12-19: 初回登録
