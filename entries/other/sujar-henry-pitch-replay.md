---
name: "pitch-replay"
genre: "other"
url: "https://github.com/Sujar-Henry/pitch-replay"
repo: "Sujar-Henry/pitch-replay"
license: "MIT"
stars: 509
language: "Python"
created: "2026-12-08"
updated: "2026-12-15"
forks: 89
open_issues: 5
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 8
size_kb: 605
archived: false
flags: ["unverified"]
risk_notes: "README本文は途中で終わっており、依存関係資料やライセンス本文は提示されていないため、詳細な依存条件とライセンス条件はREADME記載の範囲に限る。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/tokufxug/status/2131917787774021683"]
fetched_at: "2026-12-27T06:27:44.913616+00:00"
---

# pitch-replay

## 出来ること

- サッカーのトラッキングデータをピッチ上の動く点として再生し、ボール保持・パス数、軌跡、ヒートマップ、チーム形状、選手ごとの速度・距離を表示する。GUIでの再生に加え、同じレンダラーからMP4を書き出せる。統計JSONの出力にも対応。READMEによると、表示はGPU・学習済みモデル・映像素材を必要としない。

## 目的・背景

- トラッキングデータをClip形式に変換し、統計処理、pygame表示、FFmpegへのフレーム出力に分けた構成。READMEは、インポーターや描画パネルを置き換えやすく、動画モデルをビューアーに持ち込まずに拡張できると説明している。

## 依存関係

- READMEに記載された導入方法はuvを使ったPythonパッケージの編集可能インストール（`uv pip install -e ".[dev]"`）。MP4書き出しにはimageio-ffmpegのwheelと同梱実行ファイルを使う。外部FFmpegを指定する場合は`IMAGEIO_FFMPEG_EXE`を利用でき、libx264が必要。READMEはGPL/AGPLのPython依存を避ける方針と、同梱FFmpeg実行ファイルのライセンス条件に従う必要を記載している。

## 実行条件

- Python 3.11以上をサポートし、開発環境でテストされた版は3.12。READMEの導入例はuvでPython 3.12の仮想環境を作成する。通常のdemoは公開Metricaトラッキングデータを取得し、取得できない場合は決定的な合成クリップを使う。`demo --offline`ならネットワークを使わず実行できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：uvをインストールし、`git clone https://github.com/Sujar-Henry/pitch-replay.git`、`cd pitch-replay`、`uv venv --python 3.12`、`uv pip install -e ".[dev]"`、`uv run --no-editable pitch-replay demo`の順に実行する。オフライン再生例は`uv run --no-editable pitch-replay demo --offline --no-view -o build/demo`。

## 変更履歴

- 2026-12-27: 初回登録
