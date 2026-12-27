---
name: "StreamTAP3D"
genre: "3d-motion"
url: "https://github.com/Charlie839242/StreamTAP3D"
repo: "Charlie839242/StreamTAP3D"
license: "unknown"
stars: 31
language: "Python"
created: "2026-11-27"
updated: "2026-12-04"
forks: 2
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 11326
archived: false
flags: ["unverified"]
risk_notes: "READMEの性能・処理コストに関する説明は作者側の記述で、独立した実測としては確認していません。ライセンスはコードとモデル重みに関する記述であり、第三者コンポーネントには個別のライセンスが適用されます。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Machinedelusion/status/2131194001193926763"]
fetched_at: "2026-12-27T22:13:12.150295+00:00"
---

# StreamTAP3D

## 出来ること

- 単眼RGB動画ストリームのクエリ点を、各フレーム到着時に処理して追跡するリポジトリです。READMEによると、カメラ姿勢と深度のオンライン推定にABot-Reconを使用し、短期のスライディングウィンドウと追跡点ごとのfast-weight memoryで長期情報を扱います。

## 目的・背景

- 未来フレームを参照せずにストリーミングで3D点追跡を行う研究プロジェクトです。一定のフレーム単位コストで動画長に応じてメモリ使用量が増えないという説明は、READMEに記載された作者側の主張です。

## 依存関係

- READMEのセットアップ手順はPython 3.10、PyTorch 2.8.0、torchvision 0.23.0、CUDA 12.8、`requirement.txt`、`flashinfer-python`、`third_party/pointops2`のビルドを指定しています。curopeは任意で、ABot-Recon上流から取得してビルドする手順が示されています。

## 実行条件

- READMEではPyTorch 2.8.0 + CUDA 12.8でテストしたと記載されています。重みをHugging Faceから取得し、`python infer.py`で既定例を実行する手順があります。既定入力は`assets/skating.mp4`で、クエリ点は初期フレームのマスクから取得するとされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 環境作成後、READMEの指定どおりPyTorchと依存関係をインストールし、`third_party/pointops2`をビルドします。`hf download Charlie839242/StreamTAP3D tracker.pth abot_recon.safetensors --local-dir checkpoints`で重みを取得し、`python infer.py`を実行します。別入力では`--video`、`--query-mask`、`--output`を指定できます。

## 変更履歴

- 2026-12-27: 初回登録
