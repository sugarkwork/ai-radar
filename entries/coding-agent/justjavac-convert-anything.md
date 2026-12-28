---
name: "convert-anything"
genre: "coding-agent"
url: "https://github.com/justjavac/convert-anything"
repo: "justjavac/convert-anything"
license: "MIT"
stars: 14
language: "Python"
created: "2026-12-09"
updated: "2026-12-21"
forks: 2
open_issues: 0
commits_30d: 65
commit_cadence: "daily"
commits_90d: 65
size_kb: 1905
archived: false
flags: ["unverified"]
risk_notes: "README記載の認識形式数・変換器数・変換可能範囲は作者の説明で、独立した動作確認や実測は未確認です。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/CY160909/status/2130930413908414681"]
fetched_at: "2026-12-28T03:49:41.301141+00:00"
---

# convert-anything

## 出来ること

- READMEによると、自然言語の依頼から入力形式を認識し、必要に応じて中間形式を経由して変換を実行し、結果を確認するエージェント向けSkillです。画像・音声・動画・文書・データ・アーカイブなどを扱うと説明されています。例として、画像のWebP化、動画からの音声抽出、CSVからJSONへの一括変換が示されています。READMEは1,631形式の認識、386形式への出力、248個の変換器を掲げていますが、これらは作者の説明です。

## 目的・背景

- READMEは、変換要求の解釈や変換経路の計画をエージェントに任せ、実際の変換はFFmpegやPillowなどの専門ツールに委ねる設計を説明しています。処理はローカルで行い、ファイルをアップロードしないとしています。

## 依存関係

- READMEによるとSkillにはPythonランタイムが同梱されています。中核の外部依存はPillowとffmpegで、SVGラスタライズ、PDF処理、7z、HEIC/HEIF、OCRなどには用途別の追加依存が記載されています。未導入の依存はdoctorが案内すると説明されています。

## 実行条件

- READMEはWindows、macOS、Linuxを対象として挙げています。導入には `npx skills add justjavac/convert-anything`、またはリポジトリの `install.py` を使う方法が記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の導入例は `npx skills add justjavac/convert-anything` です。導入後は、例えば「Convert `./assets/logo.svg` to a 512×512 PNG with a transparent background.」のように自然言語で変換を依頼します。README冒頭の案内では、ワークスペースに `install.py` がある場合は `python install.py --json` を実行し、その後 `<skill>/scripts/convert.py doctor` で導入を確認する手順も示されています。

## 変更履歴

- 2026-12-28: 初回登録
