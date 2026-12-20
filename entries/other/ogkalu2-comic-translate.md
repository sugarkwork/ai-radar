---
name: "Comic Translate"
genre: "other"
url: "https://github.com/ogkalu2/comic-translate"
repo: "ogkalu2/comic-translate"
license: "Apache-2.0"
stars: 3039
language: "Python"
created: "2024-01-25"
updated: "2026-12-18"
forks: 355
open_issues: 112
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 10
size_kb: 29612
archived: false
flags: ["unverified"]
risk_notes: "READMEでは翻訳にGPT-4.1、Claude-4.5、Gemini-2.5を利用できるとしていますが、利用時のアカウント・APIキー・料金・利用上限の条件はREADMEから確認できません。"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/pirippi/status/2134327071568781459"]
fetched_at: "2026-12-20T08:27:51.571785+00:00"
---

# Comic Translate

## 出来ること

- 漫画などの画像からテキスト領域を検出し、OCRで読み取り、文字を消去して翻訳文を画像上に描画するツールです。READMEによると、翻訳先には記載された対応言語と「その他」も選べます。自動モードで問題がある場合は、画像をUndoしてManual Modeに切り替え、修正できます。これらはREADMEの説明であり、独立した動作確認ではありません。

## 目的・背景

- READMEは、従来の自動漫画翻訳ツールでは漫画以外のコミックや多言語への対応が十分でないとして、GPTなどの大規模言語モデルを使うプロジェクトだと説明しています。

## 依存関係

- ソースから実行する場合、READMEはPython 3.12、Git、uv、およびrequirements.txtに記載された依存関係の導入を案内しています。NVIDIA GPU利用時はonnxruntime-gpuの導入を推奨しています。CBR/RARの展開にはUnRAR、Unar、7-Zipなどの対応ツールが必要です。

## 実行条件

- README記載のソース実行手順は、Python 3.12を用意し、リポジトリをcloneしてuvで依存関係を導入した後、プロジェクトのディレクトリで`uv run comic.py`を実行する方法です。READMEはWindows・macOS向けデスクトップアプリとChromium系ブラウザー向け拡張機能も案内しています。

対応言語: READMEは翻訳元として英語、韓国語、日本語、フランス語、簡体字中国語、繁体字中国語、ロシア語、ドイツ語、オランダ語、スペイン語、イタリア語を列挙し、翻訳先にはこれらとその他の言語を挙げています。（出典: https://github.com/ogkalu2/comic-translate）
日本語対応: README記載では日本語の漫画を翻訳元として扱えます。翻訳先にも日本語を含む列挙言語を指定できます。（出典: https://github.com/ogkalu2/comic-translate）

## 最短手順

- README記載の手順：Python 3.12、Git、uvを用意し、`git clone https://github.com/ogkalu2/comic-translate`、`cd comic-translate`、`uv init --python 3.12`、`uv add -r requirements.txt --compile-bytecode`を実行します。その後、`uv run comic.py`でGUIを起動します。NVIDIA GPUを使う場合の追加手順は`uv pip install onnxruntime-gpu`です。

## 変更履歴

- 2026-12-20: 初回登録
