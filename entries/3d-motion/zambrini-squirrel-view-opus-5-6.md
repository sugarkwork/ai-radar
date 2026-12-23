---
name: "Squirrel View"
genre: "3d-motion"
url: "https://github.com/Zambrini/squirrel-view-opus-5-6"
repo: "Zambrini/squirrel-view-opus-5-6"
license: "MIT"
stars: 138
language: "Python"
created: "2026-12-22"
updated: "2026-12-23"
forks: 17
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 104
archived: false
flags: ["unverified"]
risk_notes: "READMEではM3 Proで約16秒/フレーム、合計約4時間としています。環境ごとの再現性や所要時間は独立に確認していません。再構築時は、最後の変更後に作られた素材と異なり、どんぐりと巣穴の藁の配置が変わるとREADMEに記載されています。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/NFT_Chen/status/2135464594529513626"]
fetched_at: "2026-12-23T06:20:38.843024+00:00"
---

# Squirrel View

## 出来ること

- 作者のREADMEによると、コードから30秒・1920×1080・30fpsのリス視点の森の映像を生成します。樹皮、葉、苔、植物、きのこ、どんぐり、毛のある前足などをメッシュ・ヘアカーブ・テクスチャとして作成し、Blender Cyclesで各フレームをレンダリングします。音声もベイクした動きに合わせて合成します。

## 目的・背景

- READMEは、写真・スキャン・ダウンロードしたモデル・既成音源・生成動画／画像モデルを使わず、`src/`のコードで映像内の要素を作るプロジェクトと説明しています。

## 依存関係

- README記載の依存関係はBlender 5.1、ffmpeg、Python 3.13、およびNumPy、SciPy、Numba、OpenCV、OpenEXR、scikit-imageです。既定の`python3`以外を使う場合は、`PY`にPython実行ファイルを指定します。

## 実行条件

- READMEでは、M3 Proで約16秒/フレーム、全体で約4時間としています。長時間実行時にCyclesが前足を黒い形状として描画する現象があり、原因は未特定で、GPUメモリ不足は作者の推測とされています。レンダラーはBlenderプロセスあたり最大50フレームに制限し、黒い欠落を検出した場合はその実行を破棄して再実行します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、必要なBlender・ffmpeg・Python依存パッケージを用意し、リポジトリのルートで`./make.sh`を実行することです。処理は素材生成、レンダリング、音声合成、MP4出力の順に進み、`squirrel_view.mp4`を上書きします。中断後の再開では`build/`内の完成済みフレームが保持されます。最初から作り直す場合は`build/`を削除します。

## 変更履歴

- 2026-12-23: 初回登録
