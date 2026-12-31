---
name: "Kestray"
genre: "other"
url: "https://github.com/Ciao1019/kestray"
flags: ["unverified"]
risk_notes: "機能・性能の説明は公式READMEの記載に基づく。独立した実機検証は未実施。対応自然言語はREADMEから確認できない。"
repo: "Ciao1019/kestray"
stars: 350
forks: 11
open_issues: 2
size_kb: 11700
language: "Go"
created: "2026-12-18"
updated: "2026-12-29"
archived: false
license: "AGPL-3.0"
commits_30d: 18
commits_90d: 18
commit_cadence: "weekly"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/Ryrenz/status/2138441337154179419"]
fetched_at: "2026-12-31T05:14:12.020511+00:00"
---

# Kestray

## 出来ること

- 公式READMEでは、ファイル名・文書本文・画像内文字・意味検索・録音の文字起こし・動画字幕を対象にしたローカルデスクトップ検索として説明されています。検索機能として、中国語の拼音検索、文書抽出とOCR、画像による検索、音声文字起こし、動画字幕検索、読み取り専用CLI/MCPを挙げています。これらはREADMEの説明であり、独立した実機検証はありません。

## 目的・背景

- ファイルや文書、画像、音声、動画をローカルで検索するデスクトップクライアントとして紹介されています。READMEはGoとMyGo Native UIで構築し、Electron/WebViewを使わないと説明しています。

## 依存関係

- README記載の技術・依存要素はGo、MyGo、SQLite FTS5、EmbeddingGemma 2、llama.cpp、whisper.cppです。OCRはmacOSのApple VisionまたはWindowsのWinRTを使うと説明されています。FFmpegは任意で、ビルドに同梱しないと記載されています。

## 実行条件

- README記載ではmacOSとWindowsに対応し、ソースから実行する場合はGo 1.27.3以上とMyGo v1.0.0-beta.14が必要です。配布版はmacOS向けApple Silicon/IntelとWindows x64の案内があります。意味検索用のEmbeddingGemma 2 GGUF重みは約865 MBと記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEのソース実行手順：

```sh
git clone https://github.com/Ciao1019/kestray.git
cd kestray
go run ./cmd/kestray
```

READMEには `go tool mygo dev` を使う方法も記載されています。

## 変更履歴

- 2026-12-31: 初回登録
