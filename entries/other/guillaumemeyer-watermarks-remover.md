---
name: "watermarks-remover"
genre: "other"
url: "https://github.com/guillaumemeyer/watermarks-remover"
repo: "guillaumemeyer/watermarks-remover"
license: "MIT"
stars: 31119
language: "Python"
created: "2026-08-11"
updated: "2026-12-21"
forks: 3439
open_issues: 50
commits_30d: 23
commit_cadence: "daily"
commits_90d: 38
size_kb: 2222
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/ruyi3699/status/2135979535099367567"]
fetched_at: "2026-12-24T14:55:13.419187+00:00"
---

# watermarks-remover

## 出来ること

- READMEの説明では、不可視Unicode文字・特殊な空白・双方向制御文字・タグ文字をPythonスクリプトで処理し、統計的なテキスト水印にはエージェントによる書き換えと任意のフックを使う。ファイルについてはC2PA、EXIF、XMP、文書プロパティを対象に挙げ、PNG、JPEG、WebP、AVIF、HEIC、BMP、GIF、TIFF、SVG、PDF、DOCX、XLSX、PPTX、EPUB、ODT、HTML、Markdown、MP4などを列挙している。これはREADMEに記載された機能説明であり、各形式での実用性を独立に確認したものではない。

## 目的・背景

- READMEは、利用者自身が所有するコンテンツのプライバシーと整理を目的として説明している。Claude、Gemini、Mistral、OpenAIなどの来歴表示やテキスト水印のエコシステムを対象として挙げているが、各ベンダーの方式への有効性はREADMEの記述として扱う。

## 依存関係

- READMEは、サービスを標準ライブラリのみのPython実装とし、インストーラーについてPython 3.10以降・依存パッケージなしと記載している。エージェントスキルはHTTPサービスを呼び出す薄いクライアントで、スキルの利用にはサービス起動が必要と説明している。

## 実行条件

- READMEの記載では、Python 3.10以降を使い、スキル利用時はリポジトリのHTTPサービスを起動する。例として `make serve`、Windowsでは `py service/scripts/server.py --host 127.0.0.1 --port 8765` を示している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載例では、エージェントスキルを `python3 install_skill.py --skill remove-ai-marks --target claude-code` でインストールし、サービスを起動して利用する。Windowsでは `py` を使う例も記載されている。

## 変更履歴

- 2026-12-24: 初回登録
