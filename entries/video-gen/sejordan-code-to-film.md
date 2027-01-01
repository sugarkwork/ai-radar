---
name: "code-to-film"
genre: "video-gen"
url: "https://github.com/sejordan/code-to-film"
repo: "sejordan/code-to-film"
license: "MIT"
stars: 0
language: "Python"
created: "2026-11-26"
updated: "2026-11-26"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 3
size_kb: 253
archived: false
flags: ["unverified"]
risk_notes: "READMEではVoxtralとFish Audio Drama 3の両モデルをnon-commercial use onlyと記載している。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/yeemio/status/2138143388700664244"]
fetched_at: "2027-01-01T18:14:50.002706+00:00"
---

# code-to-film

## 出来ること

- BlenderのCyclesをPythonから操作して、セット・小道具・カメラ移動をスクリプトで作成し、映像をレンダーできる。音はnumpyの演算で合成し、音声はmlx-audio経由でローカル実行する2種類のTTSモデルを利用できる。ffmpegで編集し、タイトルやフェードなどを加える。作品フォルダーごとにショット、セット、音、台詞を定義し、プレビューから完成映像まで処理する構成。

## 目的・背景

- READMEでは、コードで短編映画やポッドキャストを制作する構成として説明されている。9.5秒のサンプル映画と1分のサンプルポッドキャストが用意され、各工程を通す例として案内されている。

## 依存関係

- README記載: uv、Blender 5.3、ffmpeg。音声モデルはmlx-audio経由で利用し、初回実行時にHugging Faceから各数GBのモデルを取得する。クラウドGPU利用は任意で、RunPod APIキーまたはvastai CLIのログインが必要とされる。

## 実行条件

- READMEではApple Silicon搭載Macを、mlx-audioで音声モデルを動かす条件としている。映像と音の処理はBlenderが動作する環境で利用可能と記載。READMEには例の静止画生成がMシリーズMacで約10秒、全体プレビューが約2分との記載があるが、これはREADME記載の実行例であり独立測定ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、`uv sync`後、`uv run python shared/fetch_assets.py --film example`で素材を取得し、必要に応じて`shared/post/voice.py lines --film example`で台詞を生成する。Blenderをバックグラウンド起動して`shared/blender/motion.py`を実行し、`shared/preview.py`で静止画または低解像度プレビューを作成する。その後`shared/post/soundtrack.py`で音声を作り、`shared/post/compose.py`でプレビュー映像を編集する。新規作品は`films/<name>/`にtimeline.pyとショットで使う場所のファイルを作り、必要に応じてsound.pyとdialogue.pyを追加する。

## 変更履歴

- 2027-01-01: 初回登録
