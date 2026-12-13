---
name: "michaelboeding/skills"
genre: "agent-framework"
url: "https://github.com/michaelboeding/skills"
repo: "michaelboeding/skills"
license: "MIT"
stars: 33
language: "Python"
created: "2025-12-30"
updated: "2026-10-14"
forks: 2
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 5
size_kb: 16151
archived: false
flags: []
type: "repo"
added: "2026-12-13"
first_seen: "2026-12-13"
risk_notes: ""
sources: ["https://x.com/edosan_ai/status/2132083125325037834"]
fetched_at: "2026-12-13T13:29:03.086386+00:00"
---

# michaelboeding/skills

## 出来ること

- READMEでは、単一目的のエージェントスキルと、複数のスキルやサブエージェントを組み合わせる上位のエージェントスキルを紹介している。画像・動画・音声・音楽の生成、チャートやスライドの作成、メディア処理などが例として挙げられている。

## 目的・背景

- READMEは、Agent Skills標準に沿った個人用スキル集と説明している。Claude Codeおよび他のAIアシスタントでの利用を掲げている。

## 依存関係

- READMEによると、多くのスキルでPythonパッケージが必要。共通要件はPython 3.10以降とpip。記載されたパッケージにはgoogle-genai、matplotlib、numpy、python-pptx、Pillow、rembgがある。FFmpegはメディア処理用の任意ツールとして記載されている。スキルによっては各種APIキーも必要。

## 実行条件

- READMEはClaude Code向けのプラグイン導入と、他ツール向けのskills/フォルダーのコピーを案内している。Python依存関係はscripts/install.shまたはpip install -r requirements.txtで導入する手順が記載されている。一部のGoogle系スキルについて、Google Cloud SDK、認証、プロジェクト設定、Vertex AI APIの有効化が必要となる構成も説明している。個々のスキルの実行条件は異なる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のClaude Code向け手順は、Claude Codeで「/plugin marketplace add michaelboeding/skills」を実行し、続けて「/plugin install skills@michaelboeding-skills」を実行すること。他のツールではskills/フォルダーをプロジェクトにコピーするか、利用ツールのスキル導入手順に従う。Python依存関係が必要な場合は、skillsディレクトリから「./scripts/install.sh」または「pip install -r requirements.txt」を実行する。

## 変更履歴

- 2026-12-13: 初回登録
