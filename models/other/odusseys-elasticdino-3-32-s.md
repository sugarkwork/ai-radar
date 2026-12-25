---
name: "ElasticDino 3 32-S"
genre: "other"
url: "https://huggingface.co/odusseys/elasticdino-3-32-S"
model: "odusseys/elasticdino-3-32-S"
license: "ElasticDinoの配布ライセンスは不明。基盤モデルはDINOv3 License。"
flags: ["unverified"]
risk_notes: "ElasticDino自体の配布ライセンスはモデルカードと公式READMEに明記されていない。基盤のDINOv3には別途Metaのライセンスとアクセス条件がある。論文の性能比較は著者による報告であり、このDINOv3版で同じ速度・メモリ使用量が得られるかは未確認。"
downloads: 8
likes: 1
created: "2026-11-06"
updated: "2026-11-08"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/cutetoxicguy/status/2123363655974572171"]
fetched_at: "2026-12-25T02:05:16Z"
---

# ElasticDino 3 32-S

## 出来ること

- RGB画像から256×256の密な特徴マップを生成するDINOv3 ViT-S/16-plus用アダプター。公式READMEの出力例は形状 (1, 384, 256, 256)。特徴マップはセグメンテーションや深度推定などの後段処理に利用できる。配布物自体がクラスラベルや深度画像を直接出力するとは記載されていない。[モデルカード](https://huggingface.co/odusseys/elasticdino-3-32-S)・[公式README](https://github.com/odusseys/ElasticDino)

## 目的・背景

- DINOの粗い特徴グリッドで物体境界が混ざる問題に対し、著者らは画像構造に沿う空間変形とアップサンプリングを組み合わせる方法を提案。論文では密な予測タスクでの精度と計算効率を評価している。小さな穴や細い構造の復元には限界があると著者らは報告する。[論文](https://arxiv.org/abs/2611.16984)

## 収録ファイル

- 配布ページには elasticdino-3-32-S.pth（109 MB）、config.json、README.md、.gitattributes がある。設定はDINOv3、入力特徴384次元、開始サイズ32、目標サイズ256を指定する。[配布ファイル一覧](https://huggingface.co/odusseys/elasticdino-3-32-S/tree/main)・[設定](https://huggingface.co/odusseys/elasticdino-3-32-S/blob/main/config.json)

## 実行条件

- 公式GitHubのPython実装を使用する。READMEの推論用インストール例は torch、torchvision、huggingface_hub、pillow、transformers>=4.57,<5。DINOv3の重みへのアクセスにはMetaの条件への同意とHugging Face認証が必要。READMEはCUDAが利用可能ならGPU、利用できなければCPUを選択する例を示す。OSや必要メモリの最低条件は確認できない。[公式README](https://github.com/odusseys/ElasticDino)・[Metaの基盤モデル](https://huggingface.co/facebook/dinov3-vits16plus-pretrain-lvd1689m)

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式リポジトリを取得してPython環境と依存関係を用意し、基盤モデルのアクセス条件を確認して認証する。elasticdino.model.elasticdino から ElasticDino を読み込み、ElasticDino.from_pretrained("odusseys/elasticdino-3-32-S") でロードする。eval() と torch.inference_mode() を使用し、RGB画像を渡す。RGBテンソルも (3,H,W) または (B,3,H,W) で入力でき、uint8は0〜255、浮動小数点は0〜1とする。非正方形画像は中央でクロップされ、出力にはバッチ次元が残る。[公式README](https://github.com/odusseys/ElasticDino#usage)

## 変更履歴

- 2026-12-25: 初回登録
