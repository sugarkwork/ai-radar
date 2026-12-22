---
name: "chaiNNer"
genre: "image-gen"
url: "https://github.com/chaiNNer-org/chaiNNer"
repo: "chaiNNer-org/chaiNNer"
license: "GPL-3.0"
stars: 6254
language: "Python"
created: "2021-09-07"
updated: "2026-11-13"
forks: 390
open_issues: 305
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 20
size_kb: 38244
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135000332401025262"]
fetched_at: "2026-12-22T00:54:16.589513+00:00"
---

# chaiNNer

## 出来ること

- 画像処理ワークフローをノードで構成するクロスプラットフォームGUI。ニューラルネットワークを使った画像アップスケールのほか、画像の一括処理や動画の読み込みを含む処理チェーンを作成できる。

## 目的・背景

- 画像アップスケール用途から発展した、画像処理タスクを柔軟に組み合わせるためのアプリケーション。X投稿ではAIアニメ制作パイプラインの「Smoother & Sharper」枠で紹介されている。

## 依存関係

- 組み込みPythonを利用でき、Pythonを別途インストールせずに起動可能。システムPythonを使う設定ではPython 3.10以降が必要で、3.11以降を推奨。アップスケールにはDependency ManagerからPyTorch、NCNN、ONNX、TensorRTの対応フレームワークのいずれかを導入する。

## 実行条件

- Windows、macOS、Linuxに対応。macOS 10.x以下、Windows 8.1以下は非対応。GPUやモデル形式によって利用できる推論フレームワークが異なる。LinuxでClipboardノードを使う場合、xclipまたはWayland向けのwl-copyが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの手順: Releasesから使用環境に合うインストーラーを取得して実行する。起動後、右上のDependency Managerから対応するニューラルネットワークフレームワークを導入する。ノード選択欄からノードを追加し、ハンドルを接続して処理チェーンを作る。画像フォルダーの一括処理にはLoad Images、動画入力にはLoad Videoを使い、上部の緑色のRunボタンで実行する。Load ImagesとLoad Videoなど、バッチ反復を行うノードは同じチェーンで併用できない。

## 変更履歴

- 2026-12-22: 初回登録
