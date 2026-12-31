---
name: "Lue"
genre: "tts-audio"
url: "https://github.com/paulilaaso/lue"
repo: "paulilaaso/lue"
license: "GPL-3.0"
stars: 828
language: "Python"
created: "2025-08-16"
updated: "2026-12-08"
forks: 50
open_issues: 3
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 3655
archived: false
flags: ["unverified"]
risk_notes: "READMEはEdge TTSを既定としインターネット接続が必要と記載。Kokoroは任意のローカル・オフライン構成だが、追加パッケージとPyTorchの導入が必要。README記載の対応言語数は100+で、個別言語の一覧や日本語対応は提示された本文から確認できない。実用・再現性は独立確認していない。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/beautysheep1/status/2138396208955613534"]
fetched_at: "2026-12-31T12:27:13.536794+00:00"
---

# Lue

## 出来ること

- 端末でEPUB、PDF、TXT、DOCX、HTML、RTF、Markdownを読み上げ付きで閲覧する。READMEはEdge TTSを既定、Kokoro TTSをローカル・オフラインの選択肢として説明し、読み上げと同期する単語ハイライト、自動スクロール、章移動、読書位置の保存・復元、再生速度調整、キーボード・マウス操作を記載している。

## 目的・背景

- 読むことと聴くことを組み合わせた端末内の読書ワークフローを提供する。進捗を保存し、読み上げ中の表示位置を追従させることをREADMEが機能として説明している。

## 依存関係

- FFmpegが音声処理に必須。Kokoro TTSを使う場合はespeakが任意依存として記載され、Kokoro関連パッケージとPyTorchの追加導入手順がある。標準のEdge TTSはインターネット接続を要する。

## 実行条件

- READMEはmacOS、Linux、Windows（WSL経由）を記載。基本導入はPythonパッケージをインストールし、`lue path/to/your/book.epub` のようにファイルを指定して起動する。WindowsではWSLとUbuntu環境の準備手順が示されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- macOS/LinuxではFFmpegを導入し、`pip install lue-reader` を実行後、`lue --guide` で操作ガイドを確認し、`lue path/to/your/book.epub` で起動する。既定のEdge TTSにはインターネット接続が必要。

## 変更履歴

- 2026-12-31: 初回登録
