---
name: "Fusion Pixel Font（缝合像素字体）"
genre: "other"
url: "https://github.com/TakWolf/fusion-pixel-font"
repo: "TakWolf/fusion-pixel-font"
license: "MIT"
stars: 3570
forks: 71
open_issues: 23
size_kb: 82838
language: "Python"
created: "2022-03-15"
updated: "2026-12-05"
archived: false
commits_30d: 10
commits_90d: 99
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・実行条件。"
type: "repo"
added: "2026-12-06"
first_seen: "2026-12-06"
sources: ["https://x.com/dextune/status/2120813853927727144"]
fetched_at: "2026-12-06T13:55:08.074301+00:00"
---

# Fusion Pixel Font（缝合像素字体）

## 出来ること

- 公式READMEによると、泛ラテン・泛中日韩のピクセルフォントを8、10、12ピクセルで提供する。等幅モードは半幅または全幅で文字を配置し、厳密な整列に向く。比例モードは字形に応じて幅を配分し、字間・行高をより自然にし、字偶距調整に対応する。オンラインのプレイグラウンドで表示を確認できる。

## 目的・背景

- READMEでは、「方舟像素字体」を基礎に、同じサイズに適合する他フォントで字形を補う一時的な移行策として説明している。複数のフォント由来の字形を組み合わせているため、言語別字形は補完的なものであり、README自身が過度な期待をしないよう記している。

## 依存関係

- 構築プログラムの依存先としてPixel Font Builder、Pixel Font Knife、FontTools、unicodedata2、Unidata Blocks、Unicode Block Translations、Character Encoding Utils、PyYAML、Pillow、Beautiful Soup、Jinja、HTTPX、tqdm、Loguru、Cyclopts、pytestを列挙している。

## 実行条件

- READMEにはビルド環境のOS、Pythonのバージョン、依存関係の導入方法は記載されていない。配布フォントはGitHub Releasesから取得できる。

対応言語: 字体字形版本：拉丁文字（latin）、简体中文（zh-Hans）、繁体中文（zh-Hant）、香港繁体字形（zh-HK）、台湾繁体字形（zh-TW）、日语（ja）、韩语（ko）。対象はフォントの字形・組版環境であり、文章生成などの言語機能ではない。（出典: https://github.com/TakWolf/fusion-pixel-font）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. GitHub Releasesからフォントを取得する。2. プレイグラウンドで表示を確認する。3. GodotまたはUnityへの組み込み・ローカライズ例はREADME記載の各サンプルプロジェクトを参照する。READMEはサンプルへのリンクを示しているが、具体的な導入コマンドや設定手順は掲載していない。

## 変更履歴

- 2026-12-06: 初回登録
