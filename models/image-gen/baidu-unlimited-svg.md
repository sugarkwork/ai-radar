---
name: "Unlimited-SVG"
genre: "image-gen"
url: "https://huggingface.co/baidu/Unlimited-SVG"
model: "baidu/Unlimited-SVG"
license: "mit"
downloads: 41802
likes: 3308
created: "2026-11-25"
updated: "2026-12-14"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 本文に記載した事項。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/jun1228909/status/2131039863537553760"]
fetched_at: "2026-12-15T07:25:34.351599+00:00"
---

# Unlimited-SVG

## 出来ること

- 画像を構造化された編集可能なSVGとして生成するマルチモーダルモデル。公式資料は2048×2048の画像をタイル分割せずに処理する推論例を示しています。細部の再現性や生成品質は入力画像や設定に左右され、ここでは独立に検証していません。

## 目的・背景

- 複雑な画像から長いSVGを生成する用途を想定し、公式資料はDeepSeek-OCRを基にした画像エンコーダーとMoE構成を説明しています。約0.5Bの活性化パラメータで動作するという説明、および長い出力を実用的な速度で生成できるという説明は、開発者による記述です。

## 収録ファイル

- Hugging FaceのモデルリポジトリにはREADME、設定・トークナイザー関連ファイル、Pythonのモデル実装、Safetensors重みが掲載されています。公式GitHubリポジトリにはREADME、LICENSE、Transformers用およびvLLM用の推論スクリプトがあります。

## 実行条件

- 公式READMEのTransformers手順は、x86-64 Linux、uv、互換性のあるNVIDIAドライバー、空きのあるBF16対応GPUを前提とし、Python 3.12と指定バージョンのPyTorch、Transformers、画像処理等の依存関係を記載しています。初回実行時にHugging Faceから重みを取得します。ライセンスはモデルカードとリポジトリでMITと表示されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式READMEのTransformers例に従う場合、リポジトリのルートでPython 3.12の仮想環境を作成し、README記載のバージョンで依存関係をインストールします。READMEの例を `infer_hf.py` として保存し、入力画像の長辺が2048ピクセルになるよう縦横比を保って2048×2048のキャンバスに配置してから、`CUDA_VISIBLE_DEVICES=0 .venv-svg-hf/bin/python infer_hf.py /path/to/image.png` を実行します。例では生成結果を `output.svg` に保存し、SVGとして解析できるか検査します。温度は既定でgreedy生成。READMEはCAD・図表には低め、自然画像には高めの値を推奨しています。手順は公式資料に記載されていますが、実機での動作や生成品質は未確認です。

## 変更履歴

- 2026-12-15: 初回登録
