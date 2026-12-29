---
name: "Umi-OCR"
genre: "other"
url: "https://github.com/hiroi-sora/Umi-OCR"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿はRapidOCRとPaddleOCRの両方を内蔵すると述べるが、READMEのScoop配布はエンジン別の選択式で、両パッケージを同時にインストールしないよう案内している。 元投稿はRapidOCRとPaddleOCRの両方が内蔵されると述べているが、READMEのScoop版はエンジン別の選択式で、両方を同時にインストールしないよう案内している。OCRの対応言語と日本語認識の可否、検索可能PDFの元レイアウト再現性、具体的な依存関係の詳細は添付READMEだけでは確認できない。"
repo: "hiroi-sora/Umi-OCR"
stars: 49769
forks: 4854
open_issues: 375
size_kb: 281373
language: "Python"
created: "2022-03-28"
updated: "2025-11-20"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/KOF97AI/status/2137826863930384555"]
fetched_at: "2026-12-29T16:27:53.930195+00:00"
---

# Umi-OCR

## 出来ること

- 公式READMEによると、スクリーンショットや画像の一括OCR、スキャン文書の文字抽出と二層の検索可能PDFへの出力、QRコードの読み取り・生成に対応する。無視領域を指定して透かしやヘッダー・フッターを除外できる。無視されるのは領域内に完全に収まったテキストブロックである。コマンドラインとHTTPによる外部呼び出しも案内されている。

## 目的・背景

- ローカルで画像や文書をまとめて文字認識するための、無料・オープンソースのオフラインOCRツール。READMEは解凍してネットワークなしで実行できると説明している。

## 依存関係

- READMEは対応するオフラインOCRエンジンとしてPaddleOCR-jsonとRapidOCR-jsonを挙げ、実行環境フレームワークにカスタマイズ版PyStandを挙げている。Scoop向けにはエンジン別のパッケージが案内されている。

## 実行条件

- READMEはWindows 7 x64とLinux x64を対象としている。配布版は.7zまたは自己解凍形式で提供され、READMEにはWindowsでの起動方法が記載されている。ソースから構築する場合は、プラットフォーム別の実行環境リポジトリを参照する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式リリースページから配布版を入手して解凍する。WindowsではREADMEに従いUmi-OCR.exeを起動し、スクリーンショットOCRまたは文書認識を選ぶ。一括OCRの無視領域は設定から編集画面を開き、右ボタンを押しながら矩形で指定する。

## 変更履歴

- 2026-12-29: 初回登録
