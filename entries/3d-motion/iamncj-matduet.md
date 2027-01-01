---
name: "MatDuet"
genre: "3d-motion"
url: "https://github.com/iamNCJ/MatDuet"
repo: "iamNCJ/MatDuet"
license: "AGPL-3.0"
stars: 33
language: "Python"
created: "2026-12-29"
updated: "2027-01-01"
forks: 6
open_issues: 1
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 87
archived: false
flags: ["unverified"]
risk_notes: "READMEの記述に基づく未検証の登録。MatDuetはLinux、Python 3.13、FFmpeg、Blenderランタイムライブラリと、サインイン済みのCodexまたはClaude Code CLIを要求する。既定手順はCUDA 13版PyTorchを導入し、初回にVGG19/AlexNet重みをダウンロードする。Pythonシェーダーをエージェントが作成し、ローカル検証器はセキュリティサンドボックスではない。READMEはAGPL-3.0と記載。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/Stefan_3D_AI/status/2138983012218130829"]
fetched_at: "2027-01-01T14:59:54.228877+00:00"
---

# MatDuet

## 出来ること

- 画像またはテキスト説明を手がかりに、編集可能なBlenderプロシージャルマテリアルを作成する。出力はシェーダーノードグラフを構築するPythonプログラム。READMEによると、生成した観察動画から6つの正面照明フレームと6つの斜め視点フレームを取り出し、グラフのパラメーターを最適化した後、画像評価と視覚的な批評を使ってグラフを反復修正する。写真または説明から動画を生成する機能はVideoNeuMat側にあり、MatDuet単体には互換性のある81フレーム動画を渡す。

## 目的・背景

- 単一画像や説明だけでは、表面の模様と照明反射を区別しにくいという課題に対し、照明と視点を変えた観察動画を使って、見た目と表面の凹凸を考慮したプロシージャルシェーダーを組み立てる研究用ツールとして説明されている。READMEはICLR 2027の研究として紹介している。

## 依存関係

- README記載のローカル実行手順では、PyTorch 2.12.1、torchvision 0.27.1、requirements-local.txt、diff-bpyの指定コミット c1cc663 を導入する。CodexまたはClaude Code CLIを利用し、初回実行時にVGG19とAlexNetの重みをダウンロードする。

## 実行条件

- Linux、Python 3.13、FFmpeg、Blenderランタイムライブラリが必要。Ubuntuの追加ライブラリとしてlibsm6、libxext6、libxrender1、libxi6、libxkbcommon0、libgl1、libegl1、libgomp1をREADMEが挙げる。既定のPyTorch導入例はCUDA 13向け。CPU実行も可能で、CPU版PyTorchを選びMA_DEVICE=CPUを設定するが、READMEは精緻化により時間がかかるとしている。入力動画はVideoNeuMatの軌道に従う正方形81フレーム。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、リポジトリをcloneし、Python 3.13の仮想環境を作成して有効化する。README記載のCUDA 13版PyTorchとrequirements-local.txt、指定コミットのdiff-bpyをインストールし、import確認後に `python run_material.py material.mp4 -o work/material` を実行する。Codexが既定エージェントで、Claude Codeは `--agent claude` で選択する。各実行には新しい出力ディレクトリを使う。

## 変更履歴

- 2027-01-01: 初回登録
