---
name: "OpenCAMLib"
genre: "other"
url: "https://github.com/aewallin/opencamlib"
repo: "aewallin/opencamlib"
license: "LGPL-2.1"
stars: 570
language: "C++"
created: "2011-07-14"
updated: "2026-10-17"
forks: 181
open_issues: 23
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 10
size_kb: 12730
archived: false
flags: ["unverified"]
risk_notes: "投稿文はこのリポジトリを「12 GitHub repos」からなるAI機械設計ワークフローの一部として紹介していますが、添付READMEで確認できるのはOpenCAMLibのツールパス生成機能です。Claudeとの連携、5軸加工、応力シミュレーション、G-code出力の対応はREADMEから確認できません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/everyonebpup/status/2135761279956447303"]
fetched_at: "2026-12-24T03:35:09.954582+00:00"
---

# OpenCAMLib

## 出来ること

- CNCミルや旋盤向けの3Dツールパス生成ライブラリです。READMEでは、指定した(x,y)位置からカッターをモデルに接触するまで下げるDrop-cutterと、一定のz高さでモデル形状に沿ってxy平面上を進むWaterlineツールパスを作るPush-cutterを説明しています。対応カッターとして円筒、ボール、ブルノーズ、円錐、複合形状を挙げています。

## 目的・背景

- READMEによると、OpenCAMLibはC++で実装されたCNC加工用ツールパス生成ライブラリです。Python、Node.js、ブラウザー向けのバインディングがあります。

## 依存関係

- ソースビルドにはC++14以上をサポートするコンパイラー、Git、CMake 3.18以上、Boostヘッダーが必要です。PythonバインディングのビルドにはPython開発ヘッダーも必要です。READMEではpipによるPythonパッケージのビルド時にpybind11が自動でインストールされるとしています。

## 実行条件

- READMEはWindows、macOS、Linux向けのプリコンパイル済みライブラリを案内しています。PythonパッケージはPython 3.9〜3.14向けのプリコンパイル済みライブラリがあり、ソースからのPythonバインディングのビルド要件はPython 3.8以上です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Pythonでは `pip install opencamlib` でインストールできます。Blender付属などPATH外のPythonに入れる場合は、そのPythonのインタープリターで `-m pip install opencamlib` を実行する方法がREADMEに記載されています。C++のソースビルドは、README記載の依存関係を用意し、リポジトリを取得して `mkdir build`、`cmake .. -D BUILD_CXX_LIB="ON"`、`cmake --build .`、`cmake --install .` の順に実行します。

## 変更履歴

- 2026-12-24: 初回登録
