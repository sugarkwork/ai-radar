---
name: "LHM"
genre: "3d-motion"
url: "https://github.com/aigc3d/LHM"
repo: "aigc3d/LHM"
license: "Apache-2.0"
stars: 2703
language: "Python"
created: "2025-03-13"
updated: "2026-03-17"
forks: 217
open_issues: 53
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 21121
archived: false
flags: ["unverified"]
risk_notes: "READMEの末尾が途中で切れているため、ローカルGradio実行の詳細手順は確認できない。推論時間などはREADME記載値で、独立実測ではない。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/dogahack/status/2124809683550560300"]
fetched_at: "2026-11-24T04:29:13.553876+00:00"
---

# LHM

> 出典の確認日時: 2026-11-24 04:28 UTC ～ 2026-11-24 04:29 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- READMEでは、LHMを人間の3D表現を扱う公式PyTorch実装として紹介し、モーション系列入力による推論、Hugging FaceとModelScopeで配布する複数のモデル重み、ComfyUI向けモーション抽出・アニメーション推論ノードを案内している。モデル表の推論時間はLHM-MINI 1.41秒、LHM-500MとLHM-500M-HF 2.01秒、LHM-1.0BとLHM-1B-HF 6.57秒と記載されているが、条件の詳細や独立した測定結果はここでは確認できない。

## 目的・背景

- READMEはTongyi Lab（Alibaba Group）のICCV 2025実装として掲載している。更新欄では、LHM++について任意視点入力、高効率化、8視点入力でGPUメモリ8GBという作者側の説明がある。これは別リポジトリへの案内であり、この候補LHMの機能として扱わない。

## 依存関係

- READMEにはPython 3.10、CUDA 11.8または12.1でインストールをテストしたとの記載があり、Docker手順ではnvidia-dockerを要求している。依存パッケージの詳細はREADMEからリンクされるINSTALL.mdを参照する構成。

## 実行条件

- README記載では、Linux Docker手順はCUDA 12.1向け。Windowsでは仮想環境を作成し、install_cu121.batを実行後にapp.pyを起動する手順がある。CUDA 11.8/12.1向けのインストールスクリプトも案内されている。ローカルGradioでLHM-500Mを動かすには少なくとも24GBのGPUメモリが必要との記載がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのWindows手順では、プロジェクトフォルダで `python -m venv lhm_env`、`lhm_env\Scripts\activate`、`install_cu121.bat` を実行し、続けて `python ./app.py` を起動する。モデル重みは手動で取得しない場合、自動ダウンロードされるとの説明がある。

## 変更履歴

- 2026-12-05: 初回登録
