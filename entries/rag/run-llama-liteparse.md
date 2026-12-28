---
name: "LiteParse"
genre: "rag"
url: "https://github.com/run-llama/liteparse"
repo: "run-llama/liteparse"
license: "Apache-2.0"
stars: 13807
language: "Rust"
created: "2026-02-09"
updated: "2026-12-26"
forks: 995
open_issues: 84
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 21211
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿はOCRia-nanoを8.1Mパラメータと説明するが、READMEのベンチマーク表はOCRia-nano-1.0を8.2Mと記載。投稿のページ0.5秒未満という数値は提示されたREADME範囲で確認できない。 READMEのOCRia-nano節ではOCRia-nano-1.0を8.2Mパラメータとし、表のベンチマーク値も投稿の「8.1M」「ページ処理0.5秒未満」と一致しない。投稿の数値はREADMEで確認できず、ここでは採用していない。README記載の機能・ベンチマーク値は作者側の説明であり、独立実測ではない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/cutetoxicguy/status/2125378940131029272"]
fetched_at: "2026-12-28T07:44:46.388474+00:00"
---

# LiteParse

## 出来ること

- PDFのテキストを位置情報付きで解析し、Markdown・JSON・テキストやページ画像を出力する。OCRは同梱Tesseract、任意導入のOCRia-nano、HTTP経由のOCRサーバーに対応するとREADMEに記載。複雑な文書向けにはOCRや重い解析が必要かを事前判定できる。

## 目的・背景

- READMEでは、高速・軽量なローカルPDF解析に焦点を当て、独自LLM機能やクラウド依存を含めないツールと説明している。複雑な表、複数段組、図表、手書き、スキャン文書では結果が制約される場合があり、READMEはより高い結果を得る用途として別のクラウドサービスLlamaParseを案内している。

## 依存関係

- README記載の構成要素は、PDFium、画像等の形式変換に使うLibreOfficeおよびRustのimage・resvg・usvg crates、OCR用のTesseractまたはHTTP/カスタムOCR。OCRia-nanoは任意のOCRバックエンドとして案内されている。個別の導入条件はREADMEの該当手順を参照。

## 実行条件

- READMEはLinux、macOS（Intel/ARM）、Windowsに対応し、Rust、Node.js/TypeScript、Python、ブラウザー（WASM）から利用できると記載。PythonとNode.jsには永続ワーカープールモードがある。OCRia-nanoは任意モデルで、READMEは一度 `lit models pull ocria-nano` を実行して取得すると説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- OCRia-nanoを使う場合、README記載のコマンド `lit models pull ocria-nano` でモデルを取得し、その後LiteParseのOCRバックエンドとして利用する。ほかの利用方法・言語別導入手順は公式READMEの記載を確認。

## 変更履歴

- 2026-12-28: 初回登録
