---
name: "DeFormer"
genre: "tts-audio"
url: "https://github.com/facebookresearch/DeFormer"
flags: ["unverified"]
risk_notes: "READMEではCC-BY-NC 4.0。商用利用には制限がある。分離品質は音源・ステムによって異なり、公開評価ではSFXや打楽器の一部のスコアが低い。 GitHub APIでライセンスを確認できていません。"
repo: "facebookresearch/DeFormer"
stars: 412
forks: 37
open_issues: 4
size_kb: 187053
language: "Python"
created: "2026-12-15"
updated: "2026-12-21"
archived: false
license: "unknown"
commits_30d: 4
commits_90d: 4
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/awe0_io/status/2134933716812333414"]
fetched_at: "2026-12-21T10:39:56.161003+00:00"
---

# DeFormer

## 出来ること

- ステレオ音源をドラム、ベース、ボーカル、ピアノ、アコースティックギター、エレキギター、管楽器、音高付き打楽器、鍵盤、シタール、効果音、弦楽器の12ステムに分離する。READMEにはCLIとPython APIの使用例がある。

## 目的・背景

- 音楽制作や動画編集で、ボーカルや楽器の音を個別に扱うための音源分離。作者はMoisesDBでDeFormer-Mの全体cSDRを5.29 dBと報告している。同データセットにはシタールがなく、11ステムの平均である。

## 依存関係

- Pixi、Python 3.12、PyTorch 2.15.0。公開チェックポイントはHugging Faceのfacebook/DeFormerから取得する。READMEにはCUDA 13.2、cuDNN 9.26.0を使用した評価環境が記載されている。

## 実行条件

- 評価環境はUbuntu 24.04.3 LTS、NVIDIA H100 80GB。最低GPU要件やCPUのみでの実行条件はREADMEでは不明。Pythonの使用例はCUDAを指定している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Pixiを導入し、公式リポジトリを取得する。Hugging Faceのfacebook/DeFormerからdeformer_m.ptを取得して配置する。
```bash
git clone https://github.com/facebookresearch/DeFormer.git
cd DeFormer
pixi install
pixi run setup
```
setupが作成したconfigs/env.yamlの必要なパスを設定し、音源を指定する。
```bash
pixi run separate --ckpt deformer_m.pt song.wav -o separated/
```

## 変更履歴

- 2026-12-22: 初回登録
