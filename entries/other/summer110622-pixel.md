---
name: "Pixel"
genre: "other"
url: "https://github.com/Summer110622/Pixel"
repo: "Summer110622/Pixel"
license: "MIT"
stars: 107
language: "Python"
created: "2026-12-08"
updated: "2026-12-24"
forks: 13
open_issues: 0
commits_30d: 50
commit_cadence: "daily"
commits_90d: 50
size_kb: 1096
archived: false
flags: []
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
risk_notes: ""
sources: ["https://x.com/dextune/status/2130980859197227182"]
fetched_at: "2026-12-28T01:46:19.927157+00:00"
---

# Pixel

## 出来ること

- UTF-8バイト列をRGB tripletに可逆変換し、`[batch, sequence, 3]`のpixel tensorを入力に因果モデルを学習・評価・生成します。学習済みBPEやWordPiece語彙、tokenizer、`input_ids`は使いません。Transformersの設定・モデルインターフェースに対応し、`save_pretrained()`と`from_pretrained()`を利用できます。

## 目的・背景

- テキストをtokenizerで分割せずRGB pixel色として扱う言語モデルの研究フレームワークです。READMEは合成英語文を使った条件付きRGB実験と、同じ文・minibatch・近いパラメータ数でのbyte/BPE比較を掲載しています。作者の報告では、この単一の英語テンプレート実験でRGBの最終bits/byteは0.412、byteは0.220、BPEは0.211でした。READMEは、これらが一般的な言語能力や方式の優位性を示すものではなく、速度・同一wall-clock計算量・GPU性能も比較していないと説明しています。

## 依存関係

- READMEのインストール例は`pip install -e .`、学習・開発用追加依存関係には`pip install -e ".[train,dev]"`です。実験用依存関係は`pip install -e '.[bench]'`とされています。READMEに掲載された実験環境はPython 3.11.18、torch 2.15.0+cpu、Transformers 5.27.0です。

## 実行条件

- README記載の学習例は`python examples/train.py --text data.txt --output_dir ./pixel-checkpoint --block_size 256 --batch_size 8 --hidden_size 384 --layers 6 --heads 6`です。NVIDIA GPUではBF16対応時にBF16、非対応時にFP16を使い、CPU学習はFP32と説明されています。小さいGPUではblock size、hidden size、layers、batch sizeを下げる案内があります。READMEは他の環境での再現性を保証せず、決定性も環境をまたいだ再現を保証しないと記載しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリで`pip install -e .`を実行します。学習・開発用依存関係も使う場合は`pip install -e ".[train,dev]"`を実行します。
2. READMEの学習例を実行してcheckpointを作成します。
3. `python examples/generate.py --model ./pixel-checkpoint --prompt "Hello" --max_new_pixels 64 --temperature 0.8 --top_k 40`で生成します。決定的なargmax生成には`--greedy`を使います。
4. codecの完全な往復変換では元のbyte lengthを保持します。padding後に正確なbytesを復元するにはこの長さが必要です。

## 変更履歴

- 2026-12-28: 初回登録
