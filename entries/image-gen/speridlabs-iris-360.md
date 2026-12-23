---
name: "iris-360"
genre: "image-gen"
url: "https://github.com/speridlabs/iris-360"
repo: "speridlabs/iris-360"
license: "unknown"
language: "Python"
stars: 27
created: "2026-12-18"
updated: "2026-12-22"
forks: 2
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 11594
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/mapte_fireball/status/2135594741555499040"]
fetched_at: "2026-12-23T06:43:26.517977+00:00"
---

# iris-360

## 出来ること

- 公式READMEによると、iris-360 Devはプロンプト、写真、または両方から360°パノラマ画像を生成する9Bパラメータのオープンウェイトモデルです。出力は3Kの正距円筒図法画像と説明されています。CLIでは写真を最大4枚（16GB GPUでは3枚）指定でき、`dev`、`fast`、`base`の各variantがあります。作者は`fast`の生成時間をH100で10秒、RTX 5090で25秒、RTX 5080で約1.6〜2.3分と記載しています。これらの性能値はREADME内の作者側の説明です。

## 目的・背景

- 周囲を見渡せるパノラマを、テキストや場所の写真から作成し、360°ビューアーで利用するためのプロジェクトです。READMEは、動画制作で同じ背景を異なるカメラアングルから使う用途には言及していません。

## 依存関係

- READMEのインストール例は、Python 3.12、PyTorch 2.13、CUDA 13.0、NVIDIAドライバー580以上を前提として`uv sync --no-dev`を実行します。新しい仮想環境では`pip install -e .`も利用でき、PyTorch 2.13がインストールされると記載されています。

## 実行条件

- READMEでは、16GB GPUでの実行例としてRTX 5080を挙げ、より大きいGPUにも対応すると説明しています。CLIの例ではPythonモジュール`iris360.sample`を起動してプロンプトや画像を指定します。重みは既定で8-bitとされ、`bf16`で全精度を指定できます。必要なGPUメモリや記載範囲外の環境での動作は確認していません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のCLI手順：
```bash
git clone https://github.com/speridlabs/iris-360.git
cd iris-360
uv sync --no-dev
uv run python -m iris360.sample --prompt "a quiet alpine lake at dawn, a wooden pier" --variant fast
```
写真を使う場合は`--image front.jpg --image left.jpg --out room.png`のように指定します。

## 変更履歴

- 2026-12-23: 初回登録
