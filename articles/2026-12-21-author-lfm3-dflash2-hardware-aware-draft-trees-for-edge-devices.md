---
name: "LFM3-DFlash2: Hardware-Aware Draft Trees for Edge Devices"
genre: "article"
url: "https://huggingface.co/blog/LiquidAI/lfm3-dflash2"
published: "2026-12-21"
flags: ["unverified"]
risk_notes: "速度・NPU実行・温度上昇後の持続性はLiquid AIによる報告で、独立した実機検証は未確認。記事に記載された手順の実用性・再現性も未確認。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/rS_alonewolf/status/2135174731393605843"]
fetched_at: "2026-12-22T07:20:00.346454+00:00"
---

# LFM3-DFlash2: Hardware-Aware Draft Trees for Edge Devices

## テーマ

- Liquid AIのLFM3向けDFlash2 drafterの仕組みと、4-bitモデルをApple Silicon端末で利用する手順。

## 著者の主張

- 著者は、DFlash2が候補トークンの木を作り、対象モデルが一度のforward passで検証すると説明している。記事の測定報告では、M5 MaxでLFM3-1.7Bが1,353 tok/s（drafterなし400 tok/s）、LFM3-VL-2Bが1,283 tok/s（426 tok/s）。Galaxy S26 Ultraではそれぞれ178 tok/s（40 tok/s）、195 tok/s（51 tok/s）としている。記事によれば測定はbatch size 1、4-bit対象モデル、temperature 0.1・top-k 50・repetition penalty 1.1で実施し、Apple側は木のサイズ15、Galaxy側は34。Galaxyの全forward passはNPU上で動作し、温まった端末でも速度を維持したと著者は述べる。

## 裏取り・注意点

- 公式記事にあるMacでの手順: `git clone https://github.com/Liquid4All/lfm3-metal.git`、`cd lfm3-metal`、`make`、`uv run chat.py`。画像対応モデルは`uv run chat.py --vision`で起動し、`/image PATH`で画像を添付する。記事はM5またはA19以降のMetal 4 Neural Accelerators搭載チップが必要とし、初回起動時にHugging FaceからQ4_0モデルとDFlash2 drafterを取得すると説明している。記事の手順と主張は公式記事の記載として確認したが、コード実行や実機検証はしていない。速度値、NPU実行、持続性は著者の報告であり独立実測ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Liquid AI公式チーム記事「Up to 4.5x faster LFM3 on laptops and phones with DFlash2 drafters」: https://huggingface.co/blog/LiquidAI/lfm3-dflash2

## 変更履歴

- 2026-12-22: 初回登録
