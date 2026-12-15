---
name: "BEN3（Background Erase Network）"
genre: "other"
url: "https://huggingface.co/PramaLLC/BEN3"
model: "PramaLLC/BEN3"
license: "mit"
downloads: 2438
likes: 559
created: "2026-12-01"
updated: "2026-12-10"
flags: ["unverified"]
risk_notes: "投稿者が報告した誤差、髪の毛の仕上がり、速度の比較は独立検証されていない。投稿内でも解像度が異なる比較（SAM2+MatAnyoneは1600×900、BEN3は1024×1024）と説明されている。配布元は公開版に商用版のfusion networkが含まれないと明記している。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/ozcancelik/status/2129578936707289509"]
fetched_at: "2026-12-15T07:45:57Z"
---

# BEN3（Background Erase Network）

## 出来ること

- 配布元の説明では、BEN3はRGB画像から前景画像と8-bitのアルファマスクを生成し、単一画像・バッチ画像・動画の背景除去に対応する。公開版は3つの候補マスクを生成し、補助スコアで候補を選ぶ。透明WebMまたは背景合成MP4として動画を書き出す例もある。配布元は、商用版には境界調整などを行う独自のfusion networkが含まれる一方、公開版には含まれないと説明している。

## 目的・背景

- 配布元は、画像・動画の背景除去、前景抽出、合成などを用途として挙げている。投稿者はSAM2 Tiny＋MatAnyoneとの比較を報告し、BEN3はクリック操作なしで処理できる一方、自身のテストでは誤差が多く、髪の仕上がりや速度も劣ったと述べている。投稿者自身が比較条件の不一致やCUDAによる結果差の可能性を記しているため、これらは投稿者の観察であり、一般的な性能の確定情報ではない。

## 収録ファイル

- 配布元READMEは、モデル重みと推論コードを含む公開版を案内し、ben3.safetensors、ben3.pth、ben3.onnxの利用例を記載している。Hugging Faceのモデルカード上のライセンス表記はMIT。

## 実行条件

- 公式READMEはPythonパッケージまたはリポジトリからの利用例を掲載し、CUDAを指定した例とONNX RuntimeのCPU/CUDA実行例を示す。ONNX利用には追加依存関係があり、透明WebM出力と音声muxにはffmpegおよびffprobeが必要。必要なPython・PyTorch等のバージョンや最小ハードウェア要件は、ここで確認したREADMEの該当記載からは特定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式READMEのPython例では、`pip install git+https://github.com/PramaLLC/BEN3.git`でパッケージを導入し、`from ben3 import BEN3`、`BEN3.from_pretrained("PramaLLC/BEN3", device="cuda")`でモデルを読み込む。`model.inference(Image.open("input.jpg"))`で前景とマスクを得て、画像として保存する。動画例では`model.segment_video(...)`を使う。これらは配布元が掲載する手順で、実機での動作は未確認。

## 変更履歴

- 2026-12-15: 初回登録
