---
name: "Vision Looped MoE Transformer"
genre: "model-serving"
url: "https://github.com/alfredplpl/Vision-Looped-MoE-Transfomer"
repo: "alfredplpl/Vision-Looped-MoE-Transfomer"
license: "MIT"
stars: 1
language: "Python"
created: "2026-12-11"
updated: "2026-12-12"
forks: 0
open_issues: 0
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 18
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された性能計測は作者による特定環境での各条件1回の報告で、独立した再計測はしていません。データセットや配布チェックポイントの取得条件はREADME記載の範囲に限ります。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/alfredplpl/status/2131562850405798353"]
fetched_at: "2026-12-27T13:48:06.782701+00:00"
---

# Vision Looped MoE Transformer

## 出来ること

- VisualAtom_datasetの512×512 RGB画像をクラスフォルダ名で分類するVision Transformerの学習と推論を行えます。READMEにはCPU推論の計測手順もあります。作者はThreadripper 3960Xでスレッド数別に測定した平均推論時間を掲載しています。

## 目的・背景

- READMEでは、共有重みのTransformerブロックを複数回適用し、MoEで各トークンを1つのexpertにルーティングする構成を説明しています。

## 依存関係

- Python 3.10以上。学習にはCUDA対応版PyTorchとNVIDIAドライバーが必要で、推論専用環境ではCPU版PyTorchを使用できます。依存パッケージはリポジトリのrequirements.txtから導入する手順です。

## 実行条件

- 既定のデータセット位置はリポジトリの隣にあるVisualAtom_datasetで、クラスフォルダ直下またはimage/配下の画像を読み込めます。別の場所は--data-rootで指定します。既定の学習デバイスはcuda:0です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 依存関係を導入し、8クラスから各8枚を使う1エポックの動作確認学習を実行します。

```bash
python -m pip install -r requirements.txt
python train.py --model-size tiny --epochs 1 --max-classes 8 --max-images-per-class 8 --output checkpoints/smoke.pt
```

推論例:

```bash
python predict.py ../VisualAtom_dataset/00327/vertex_0222_instance_0809.png --top-k 5
```

## 変更履歴

- 2026-12-27: 初回登録
