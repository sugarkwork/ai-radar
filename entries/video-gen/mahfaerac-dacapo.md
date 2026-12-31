---
name: "DaCapo"
genre: "video-gen"
url: "https://github.com/Mahfaerac/DaCapo"
flags: ["unverified"]
risk_notes: "READMEは独自部分をApache License 2.0の「non-commercial use with attribution」と説明しています。商用利用条件はこの記述だけでは確定できません。第三者コンポーネントとモデル重みには別の条件が適用されます。ComfyUIノードは実験的で、READMEは推論版よりテストが少なく、結果や入力が変わる可能性があるとしています。"
repo: "Mahfaerac/DaCapo"
stars: 7
forks: 1
open_issues: 2
size_kb: 42989
language: "Python"
created: "2026-12-08"
updated: "2026-12-30"
archived: false
license: "Apache-2.0"
commits_30d: 10
commits_90d: 10
commit_cadence: "weekly"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/Machinedelusion/status/2138479507317125577"]
fetched_at: "2026-12-31T10:16:03.525275+00:00"
---

# DaCapo

## 出来ること

- 参照画像を使い、長い動画の人物を指定キャラクターに置き換えると説明されています。複数人を置き換える場合は人物ごとに参照画像を指定します。READMEによると、マスクやポーズ骨格を使わず、動き・照明・背景・他の人物・音声はそのまま保つ設計です。ComfyUI用ノードもありますが、実験的と明記されています。

## 目的・背景

- 長尺動画向けの統合キャラクター置換を目的とするリポジトリです。READMEには単一GPU推論とComfyUIノードが記載され、マルチGPUストリーミング推論と学習コード・データは未提供の項目として示されています。

## 依存関係

- 通常の単一GPU推論では、README記載のインストール手順がPyTorch、LTX-2コード、cuDNN 9.15、vLLM、OpenCV、boxmotを含む環境を作成します。ComfyUIノードはComfyUIのモデルローダーとオフロード機能、およびComfyUI内のGemma 4 vision-language modelを使うと説明されています。

## 実行条件

- 単一GPU推論の要件はLinux、NVIDIA GPUのメモリ80 GB、CUDA 12.8以降に対応するドライバー、Python 3.12、git、ffmpeg、ffprobe、空き容量約100 GBです。ComfyUIノードはRTX 4090・24 GBでテストしたとREADMEに記載されていますが、実験的で通常の推論スクリプトよりテストが少ないとされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリをcloneし、`inference`ディレクトリで`bash install.sh ./dacapo_env`を実行します。
2. READMEの手順に従い、Hugging FaceでLTX-2.5のライセンスに同意して必要な重みを取得し、DaCapo LoRAとvLLMで提供できる複数画像対応vision-language modelを用意します。
3. READMEの`dacapo.py run`例に入力動画、参照画像、置換対象の説明、モデル類のパスを指定して実行します。参照画像の幅と高さはどちらも32の倍数である必要があります。
4. ComfyUIでは`comfyui/README.md`に従ってノードを導入し、人物ごとにDaCapo Targetノードをつなぎます。

## 変更履歴

- 2026-12-31: 初回登録
