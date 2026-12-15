---
name: "Kanaria v1.0"
genre: "other"
url: "https://huggingface.co/Parakeet-Inc/kanaria"
model: "Parakeet-Inc/kanaria"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "精度・速度の評価値は作者が記載したベンチマーク結果で、独立した再測定はしていない。CPU速度はCore i9-12900KのPコア4基など、記事・モデルカード記載の条件に依存する。"
downloads: 0
likes: 18
created: "2026-12-09"
updated: "2026-12-10"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/ParakeetIncCom/status/2130938303344238611"]
fetched_at: "2026-12-15T07:15:24Z"
---

# Kanaria v1.0

## 出来ること

- 日本語音声を文字起こしする約262MパラメータのRNN-T ONNXモデル。公式モデルカードでは、約0.09〜60秒の単一発話をCPU上で認識するPython例を掲載している。作者の記事の評価では、asr-ja-benchの5データセットにおける加重平均strict CERは貪欲法で6.19%、幅4のビームサーチで6.14%。作者は話し言葉のコーパスで比較的良好な傾向、難解な漢字を含む読み上げでは弱い傾向も報告している。

## 目的・背景

- 作者の記事によると、既存モデルで発話が読み飛ばされることや、作者のモバイルPCで長い発話の認識がリアルタイムに間に合わないことを背景に、軽量さと発話の書き起こしを目指して開発された。音声全体の文脈を考慮するエンコーダ構成、学習データの整備などが説明されている。これらの設計意図・効果の説明と評価結果は作者の報告。

## 収録ファイル

- 公式モデルカードのv1.0配布物はFP32または動的INT8のONNXエンコーダ、FP32のRNN-Tデコーダとジョイナー、tokens.txt、model.json、およびPython実行例。FP32とINT8のエンコーダはデコーダ、ジョイナー、語彙を共有する。重みはApache-2.0で配布され、NOTICEに上流帰属と変更の情報がある。

## 実行条件

- 公式例はCPU上のONNX Runtimeを使い、入力音声を16 kHzモノラルに変換して認識する。モデルカードに記載の対象発話長は約0.09〜60秒。必要なPython版やOSの制限は、確認したモデルカードの該当箇所には明記されていない。

対応言語: 音声認識の入力言語として日本語。確認した公式モデルカードと作者記事では、日本語ASRとして説明されている。（出典: https://huggingface.co/Parakeet-Inc/kanaria）
日本語対応: 対応。日本語音声の文字起こしモデルとして公開され、公式カードと作者記事に日本語データセットでの評価が記載されている。（出典: https://huggingface.co/Parakeet-Inc/kanaria）

## 使い方

- 公式モデルカード掲載手順：
```sh
python -m pip install huggingface_hub
hf download Parakeet-Inc/kanaria --revision v1.0 --local-dir kanaria-v1.0 --include "onnx/v1_0/encoder.q8.onnx" "onnx/v1_0/decoder.onnx" "onnx/v1_0/joiner.onnx" "onnx/v1_0/tokens.txt" "onnx/v1_0/model.json" "examples/v1_0/python/*"
cd kanaria-v1.0
python -m pip install -r examples/v1_0/python/requirements.txt
python examples/v1_0/python/recognize.py input.wav --model-dir onnx/v1_0 --encoder q8
```
FP32エンコーダを使う場合は公式記載のダウンロード対象を `onnx/v1_0/encoder.onnx` にし、実行時に `--encoder fp32` を指定する。手順は公式資料に掲載されているが、ここでは実行・再現確認をしていない。

## 変更履歴

- 2026-12-15: 初回登録
