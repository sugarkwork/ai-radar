---
name: "DT-OCR-1.0"
genre: "other"
url: "https://github.com/ant-research/DT-OCR"
repo: "ant-research/DT-OCR"
language: "Python"
commit_cadence: "weekly"
archived: false
flags: ["unverified"]
risk_notes: "投稿にある16GB GPUでの利用とTransformers 5.9.0の必要性は、提示されたREADME本文では確認できない。Real5-OmniDocBenchは公式リーダーボードの94.11とREADME内の自社評価94.07が併記されているため、数値の出典を区別する。"
stars: 232
forks: 14
open_issues: 0
size_kb: 4526
created: "2026-12-28"
updated: "2026-12-31"
license: "Apache-2.0"
commits_30d: 9
commits_90d: 9
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/TiagerBao/status/2137860176694923449"]
fetched_at: "2026-12-31T22:33:17.410634+00:00"
---

# DT-OCR-1.0

## 出来ること

- DT-OCR-1.0は、文書画像やPDFのページレイアウトをPP-DocLayoutV4で解析し、領域ごとに文字、表、数式を認識して読み順に組み立てる文書解析モデル。READMEではMarkdown出力、数式のLaTeX表記、表のHTML表記を説明している。領域を切り出してレイアウト検出を省略する認識機能も記載されている。

## 目的・背景

- Ant Digital Technologiesが開発した、Qwen3.5をファインチューニングした0.8Bの文書認識モデル。READMEは混在する中国語・英語、複数段組、複数ページPDFを対象例として挙げる。README掲載のベンチマーク値は開発元の説明であり、独立した性能評価としては扱わない。

## 依存関係

- READMEのクイックスタートでは、モデル重みとPP-DocLayoutV4をダウンロードする構成。基本構成はvLLMを利用し、HPS構成ではLinux、Docker、NVIDIA Container Toolkit、vLLM 0.33.0、Tritonインスタンス8個、ゲートウェイワーカー4個を使うと記載されている。

## 実行条件

- READMEの基本クイックスタートに記載された条件はLinux x86_64、Python 3.10、CUDA 12.8互換ドライバーを備えたNVIDIA GPU 1基。HPSでREADME掲載の最高スループットを再現する条件は、Linux、Docker、NVIDIA Container Toolkit、80GB GPU 1基。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリのルートで `bash scripts/install.sh`、`bash scripts/download_models.sh`、`bash scripts/start.sh` を実行してサーバーを起動する。別の端末で仮想環境を有効化し、`DTOCR_LAYOUT_MODEL="$PWD/assets/layout"` を設定して `dtocr parse document.pdf -o output --visualize --skip-existing` を実行する。出力は `output/document/document.md` に作成される。

## 変更履歴

- 2026-12-31: 初回登録
