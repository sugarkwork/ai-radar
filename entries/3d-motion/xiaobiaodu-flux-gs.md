---
name: "Flux-GS"
genre: "3d-motion"
url: "https://github.com/xiaobiaodu/Flux-GS"
repo: "xiaobiaodu/Flux-GS"
license: "Apache-2.0"
stars: 100
language: "Python"
created: "2026-06-30"
updated: "2026-11-30"
forks: 9
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 64347
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: READMEのarXivバッジは2603.11531と表示する一方、リンク先は2606.30017になっている。引用情報のBibTeXは2603.11531を記載しており、対象論文のリンク先をREADME内だけでは確定できない。 READMEではMobile-4DGSをFlux-GSのより良い版として案内している。README内のarXivリンク表示とリンク先IDが一致しない（表示は2603.11531、リンク先は2606.30017）。性能や実用性は独立確認していない。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/cutetoxicguy/status/2129969196159168804"]
fetched_at: "2027-01-02T09:35:50.215061+00:00"
---

# Flux-GS

## 出来ること

- READMEによると、Gaussian Splattingモデルを学習・評価し、圧縮ファイルまたはPLYからレンダリングできる。学習したGaussian SplattingをJSON形式で保存し、点群とMLPによる展開を用いるWebGLモバイルレンダラー向けのデータとして扱う。WebGLレンダラーのコードは別リポジトリとして公開されている。

## 目的・背景

- READMEは、Flux-GSをモバイル3D Gaussian Splatting向けの「Monte Carlo Energy Aggregation」として紹介する。READMEの更新欄ではMobile-4DGSを3D・4Dタスク向けのより良い版と案内している。

## 依存関係

- README記載のセットアップではPython 3.11、CUDA 12.6向けのPyTorchとtorchvision、requirements.txtを使用する。TMC (GPCC) を別途インストールし、tmc3を環境変数に追加するか、コード内で場所を指定する。cuMLの導入案内も記載されている。

## 実行条件

- READMEは導入を容易にする構成としてCUDA 12.6とPython 3.11を推奨する。OSは明記されていない。学習にはMip-NeRF 360、Tanks & Temples、Deep Blendingのデータセットが挙げられている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、リポジトリをcloneし、Python 3.11のconda環境を作成して有効化、CUDA 12.6向けにPyTorchとtorchvisionを導入し、requirements.txtをインストールする。その後 `sh train.sh` で学習する。評価は `render.py` と `metrics.py` を実行する。モバイル描画コードはREADME記載の別リポジトリを参照する。

## 変更履歴

- 2027-01-02: 初回登録
