---
name: "realtime-3d-reconstruction"
genre: "3d-motion"
url: "https://github.com/amitkuma-1234/realtime-3d-reconstruction"
repo: "amitkuma-1234/realtime-3d-reconstruction"
license: "MIT"
stars: 0
language: "Python"
created: "2026-12-17"
updated: "2026-12-17"
forks: 0
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 10694
archived: false
flags: ["unverified"]
risk_notes: "READMEは「Limitations」節の途中で切れているため、制限事項の全体は確認できない。README記載のベンチマーク・速度・精度は作者による報告で、独立検証はしていない。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/VFXDESK/status/2135273291984326883"]
fetched_at: "2026-12-23T23:47:25.454553+00:00"
---

# realtime-3d-reconstruction

## 出来ること

- READMEによると、RGB動画を読み進めながら単眼SLAMでカメラ姿勢と疎な地図点を推定し、Depth Anything V2の相対深度をSLAM地図に合わせてTSDF融合する。色付きメッシュを生成し、READMEはglTF、.glb、.plyでの出力を説明している。動画入力ではブラウザやBlenderで開けるmesh.glbとmesh.ply、プレビュー動画、summary.jsonが出力例として示されている。精度・速度の数値はREADMEに記載された作者のベンチマーク報告。

## 目的・背景

- 深度センサーなしの通常のRGB動画から3Dメッシュを作るプロジェクトとして説明されている。READMEでは、相対深度をSLAM地図に整合させ、複数キーフレーム間の整合性を使って形状を融合する設計を記載。単眼方式のためメッシュの絶対スケールは任意とREADMEに明記されている。

## 依存関係

- READMEの説明では、PyTorch、Hugging Face Transformers、Open3D、vslamを使用する。依存関係のインストール例はrequirements.txt。CUDA対応PyTorchを推奨し、Depth Anything V2の推論はGPU上で実行すると説明されている。

## 実行条件

- README記載のQuick startは、依存関係をインストールして `python -m recon3d video my_room.mp4 --hfov 68 --out results/room --video` を実行する手順。READMEはPython 3.10以上と記載（投稿抜粋）。CUDAビルドを推奨し、Smallモデルはより高速と説明されている。DockerのCPU実行例とCUDA用ビルド引数もREADMEにある。撮影のヒントとして、横方向に移動して視差を作ること、20〜60秒程度の動画、無地の壁を避けることを挙げている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例: `pip install -r requirements.txt` の後、`python -m recon3d video my_room.mp4 --hfov 68 --out results/room --video` を実行する。出力例は `results/room/mesh.glb`、`mesh.ply`、`preview.mp4`、`summary.json`。TUMデータセット用と評価スクリプトの実行例もREADMEに掲載されている。

## 変更履歴

- 2026-12-23: 初回登録
