---
name: "Kaolin"
genre: "3d-motion"
url: "https://github.com/NVIDIAGameWorks/kaolin"
flags: ["unverified"]
risk_notes: "日本語の入出力対応と、利用環境ごとの完全なPyTorch/CUDA互換条件は添付READMEから確認できない。"
repo: "NVIDIAGameWorks/kaolin"
stars: 5204
forks: 628
open_issues: 19
size_kb: 147969
language: "Python"
created: "2019-11-14"
updated: "2026-12-09"
archived: false
license: "Apache-2.0"
commits_30d: 6
commits_90d: 8
commit_cadence: "weekly"
type: "repo"
added: "2026-12-10"
first_seen: "2026-12-10"
sources: ["https://x.com/dextune/status/2121114585642287135"]
fetched_at: "2026-12-10T01:46:42.410156+00:00"
---

# Kaolin

## 出来ること

- 公式READMEでは、KaolinをNVIDIAのPyTorch向け3D深層学習研究ライブラリと説明している。Simplicitsによるメッシュ・スプラット・点群の表現形式に依存しない物理シミュレーション、微分可能レンダリング、3D Gaussian splatのPLY/USD入出力とdensification、gsplat連携、表現形式間の変換、クォータニオン演算、可視化などを案内している。

## 目的・背景

- NVIDIAの3D研究から得た再利用可能なモジュールを、PyTorchのAPIにまとめるライブラリとしてREADMEに記載されている。

## 依存関係

- READMEのインストール例はPyTorchとCUDAのバージョンを指定してwheelを導入する形式。個別機能の追加依存関係は添付READMEだけでは確認できない。

## 実行条件

- README記載の例はkaolin 0.18.0向けで、PyTorch 2.8.0・CUDA 12.8用wheelを指定している。全対応バージョンの組み合わせはインストールガイド参照として案内されているが、添付READMEには互換性表が含まれていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、PyTorch 2.8.0・CUDA 12.8環境向けに次を実行する。

```bash
pip install kaolin==0.18.0 -f https://nvidia-kaolin.s3.us-east-2.amazonaws.com/torch-2.8.0_cu128.html
python -c "import kaolin; print(kaolin.__version__)"
```

これはREADME掲載の手順であり、ここでは実行確認していない。

## 変更履歴

- 2026-12-10: 初回登録
