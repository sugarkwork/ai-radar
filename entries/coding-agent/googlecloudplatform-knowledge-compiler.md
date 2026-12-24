---
name: "Knowledge Compiler"
genre: "coding-agent"
url: "https://github.com/GoogleCloudPlatform/knowledge-compiler"
repo: "GoogleCloudPlatform/knowledge-compiler"
license: "Apache-2.0"
stars: 437
language: "Python"
created: "2026-11-04"
updated: "2026-12-23"
forks: 26
open_issues: 1
commits_30d: 33
commit_cadence: "daily"
commits_90d: 40
size_kb: 2306
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2135696671224799604"]
fetched_at: "2026-12-24T05:53:21.776522+00:00"
---

# Knowledge Compiler

## 出来ること

- READMEによると、スライド、PDF、Office文書、Webページ、メモや作業セッションを、リンク付きMarkdownノートからなるローカル知識庫にまとめられる。OKF v0.3形式を採用し、知識庫の検索、監査、グラフ表示用CLIやWebGLビューア、複数のAIコーディングエージェント向けスキルを提供する。これらはREADMEの説明であり、ここでは独立した実機検証をしていない。

## 目的・背景

- READMEは、会話をまたいでプロジェクト知識を保持し、文書を再アップロードせずに参照できるよう、ローカルで確認可能なMarkdownメモリを提供する目的を説明している。READMEはクラウドバックエンドを使わず、プレーンなUTF-8 Markdownファイルとして保存すると述べている。

## 依存関係

- READMEの記載では、基本要件はPython 3.10以上（3.11以上を推奨）とGit。`.pptx`、`.docx`、`.xlsx`、`.html`、Markdown、Web URLの抽出はPython標準ライブラリで可能とされる。CLIでオフラインPDF抽出を行い、`pdftotext`がない環境では、任意で`pypdf`を導入する手順がある。

## 実行条件

- READMEはWindows、macOS、Linuxを対象として記載している。Antigravity向けプラグイン導入、Gemini CLIや各種コーディングエージェント向けスキル導入、またはGit clone後にPythonパッケージを編集可能モードでインストールする手順を掲載している。基本利用にクラウドアカウントやAPIキーは不要とREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のAntigravity向け手順は、`agy plugin install https://github.com/GoogleCloudPlatform/knowledge-compiler`を実行し、アプリ内でVault WebGL Graphサイドペインまたは`/ingest`、`/distill-session`、`/vault-query`、`/vault-lint`を利用する方法。CLI利用の場合はリポジトリをcloneし、`python3 -m pip install -e ".[extract]"`を実行する（Windowsでは`py -3`を使用）。

## 変更履歴

- 2026-12-24: 初回登録
