---
name: "pdf-math-formula-ocr"
genre: "eval"
url: "https://github.com/wqx11235/pdf-math-formula-ocr"
repo: "wqx11235/pdf-math-formula-ocr"
license: "MIT"
stars: 1
language: "Python"
created: "2026-11-19"
updated: "2026-11-29"
forks: 0
open_issues: 0
commits_30d: 7
commit_cadence: "weekly"
commits_90d: 27
size_kb: 1090
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された精度・速度・ハードウェア別の数値は作者による本機実測または推定で、独立検証は未確認です。閾値の大規模な人工真値データによる校正も未実施とREADMEに記載されています。再現性や利用環境での実用性は未確認です。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2124495691871379821"]
fetched_at: "2026-12-27T03:34:12.163983+00:00"
---

# pdf-math-formula-ocr

## 出来ること

- スキャンPDFをページ画像にし、MiniCPM-OCRで本文・表・数式を解析してMarkdownとLaTeXを生成します。数式ブロックはxelatexで再レンダリングし、Jevで採点して、低スコアなどの確認対象を振り分けます。READMEは、復核が数式を自動修正するのではなく、確認用の信号を出すものと説明しています。

## 目的・背景

- 作者は、長い数式が手書き注釈や隣接行の影響を受けて誤認識される問題に対し、数式を個別に切り出して再レンダリング・比較する構成を説明しています。README記載の既知の限界には、手書き注釈の数式扱い、ページをまたぐ数式の分断、数式番号の欠落、既定閾値0.6の大規模な人工真値ラベルによる未校正があります。

## 依存関係

- READMEのクイックスタートでは、Ollama、MiniCPM-OCR（Q8_0・mmproj・DSpark draft）、Jevモデル、PP-DocLayoutV3版面モデル、TeX Liveを用意し、Python仮想環境で `pip install -e .` を実行する手順が示されています。README本文にはPyMuPDF、xelatex、Windows用PowerShellスクリプトも記載されています。

## 実行条件

- READMEの具体的な実行例はWindows PowerShell形式です。PDF処理にはページ画像の長辺8157pxを維持する設定が示され、作者はOllama利用時のワーカー数・並列数などをGPUメモリ別に案内しています。Linux / WSL2とvLLMの構成も作者の性能表に記載されています。環境ごとの再現性は未確認です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の流れは、(1) Ollama、OCRモデル、Jevモデル、PP-DocLayoutV3、TeX Liveを準備、(2) リポジトリをcloneして仮想環境を作成し `pip install -e .`、(3) `config/config.example.json` をコピーしてモデルの場所・TeX・サービス接続先を設定、(4) `python -m pmocr run --pdf '<書目录>\book.pdf' --title '書名' --subtitle '副タイトル'` を実行、です。出力先は既定で `work/` とされています。

## 変更履歴

- 2026-12-27: 初回登録
