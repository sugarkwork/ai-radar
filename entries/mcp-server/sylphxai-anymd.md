---
name: "anymd"
genre: "mcp-server"
url: "https://github.com/SylphxAI/anymd"
repo: "SylphxAI/anymd"
license: "MIT"
language: "Rust"
created: "2025-04-04"
updated: "2026-12-26"
forks: 98
open_issues: 9
commits_30d: 83
commit_cadence: "daily"
commits_90d: 100
size_kb: 23625
archived: false
flags: ["unverified"]
risk_notes: "ベンチマーク値や変換品質に関する説明はREADME上の作者の報告で、独立検証は確認していません。"
stars: 1118
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/hsianghui/status/2136432938355134945"]
fetched_at: "2026-12-26T03:45:39.123289+00:00"
---

# anymd

## 出来ること

- 公式READMEによると、PDF、Word、PowerPoint、Excel、EPUB、HTML、Webページ、画像（OCR）、音声・動画（メタデータ、字幕、文字起こし）をMarkdownに変換します。CLIとローカル実行のMCPサーバーを提供し、APIキー不要と説明されています。READMEは、ページ単位の変換、フォルダの一括処理、検索、Markdown出力のページ引用アンカーも案内しています。

## 目的・背景

- READMEは、AIエージェントが各種ファイルから扱いやすいMarkdownを利用できるようにするツールとして説明しています。精度、速度、トークン削減に関する記述やベンチマーク結果はREADMEに掲載された作者側の説明です。

## 依存関係

- READMEのMCPクライアント向け手順ではNode.js 18以上が必要で、npmが実行環境向けネイティブバイナリをインストールするとしています。OCRはローカルのdoc-VLMモデルまたはTesseract、文字起こしはffmpegと同梱のQwen3-ASRを使うと記載されています。OCRのセットアップとASRモデルのダウンロードには明示的なオプトインが必要とされています。

## 実行条件

- READMEには、Windows、macOS、Linuxでの利用案内があります。npm経由ではNode.js 18以上が必要です。READMEはPyPI、Homebrew、crates.io、Docker経由の導入方法も案内しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例：

```bash
npx -y @sylphx/anymd setup
npx -y @sylphx/anymd report.pdf > report.md
```

1行目でMCPクライアントに設定し、2行目でPDFをMarkdownに変換します。特定のクライアントだけ設定する場合は `--client cursor,claude-code,codex` のように指定できます。

## 変更履歴

- 2026-12-26: 初回登録
