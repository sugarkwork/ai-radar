---
name: "ClothLab 3D"
genre: "3d-motion"
url: "https://github.com/aronhy/clothlab-3d"
repo: "aronhy/clothlab-3d"
license: "unknown"
stars: 100
language: "JavaScript"
created: "2026-12-20"
updated: "2026-12-21"
forks: 26
open_issues: 0
commits_30d: 27
commit_cadence: "daily"
commits_90d: 27
size_kb: 28569
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/KOF97AI/status/2135274383191273829"]
fetched_at: "2026-12-22T08:16:24.026618+00:00"
---

# ClothLab 3D

## 出来ること

- 公式READMEは、ブラウザー上で動くリアルタイム3D布物理・ドレープ参照ツールとして紹介しています。布のつまみ操作、留め具の解除、パターンの切り込み、姿勢切替に対応すると作者は説明しています。作者の説明では、PNG、6秒のH.264 MP4、RGB・透明PNG・ControlNet Depth・ControlNet Normal・ワイヤーフレーム等を含む1:1ピクセル整列のZIPを出力できます。ローカルのOBJ/GLB/GLTF読み込みと、端末内で処理するMediaPipe手追跡も記載されています。これらはREADMEに記載された機能であり、独立した動作検証結果ではありません。

## 目的・背景

- イラスト制作者、AIアーティスト、アパレルデザイナー向けの、布の物理挙動・ドレープ・スタジオ照明の参照環境としてREADMEに説明されています。

## 依存関係

- READMEはThree.jsとカスタムXPBDソルバーを基盤技術として挙げています。

## 実行条件

- READMEのローカル起動手順は、プロジェクトのディレクトリで `python3 -m http.server 4178 --bind 127.0.0.1` を実行し、ブラウザーでローカルサーバーを開く方法です。ソフトウェアは専有で、READMEはAll Rights Reservedと記載しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 日本語を含む4言語のUIに対応するとREADMEに記載。機能の入出力言語対応を示す記載ではない。（出典: https://github.com/aronhy/clothlab-3d）

## 最短手順

- 公式READMEの「Run Locally」に従い、プロジェクトのディレクトリで `python3 -m http.server 4178 --bind 127.0.0.1` を実行し、ブラウザーで `http://127.0.0.1:4178/` を開きます。

## 変更履歴

- 2026-12-22: 初回登録
