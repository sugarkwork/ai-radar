---
name: "Resource2Skill"
genre: "agent-framework"
url: "https://github.com/microsoft/Resource2Skill"
flags: ["unverified"]
risk_notes: "投稿のExcel・PPTスコア改善値は添付READMEでは確認できないため掲載しない。自然言語の対応範囲は不明。"
repo: "microsoft/Resource2Skill"
stars: 665
forks: 77
open_issues: 11
size_kb: 347969
language: "Python"
created: "2026-05-12"
updated: "2026-12-02"
archived: false
license: "MIT"
commits_30d: 2
commits_90d: 5
commit_cadence: "monthly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/CY160909/status/2123386925838975147"]
fetched_at: "2026-12-25T02:06:43.098110+00:00"
---

# Resource2Skill

## 出来ること

- 動画教材、参考成果物、記事、コードから再利用可能な実行スキルを抽出する。READMEではWebページ、PowerPoint、Excel、Blender、REAPER形式の音声を対象としている。実行時は skills_wiki/<domain>/ と skills_library/<domain>/ を利用する。

## 目的・背景

- 人が作成した教材や参考資料の手順を、エージェントが検索・組み合わせ・実行できるスキルとして再利用するための実装。

## 依存関係

- Python 3.11 と requirements.txt。Web は Playwright の Chromium、PowerPoint のレンダリングは LibreOffice、Blender は bpy、REAPER形式の音声は fluidsynth と General MIDI サウンドフォントを使用する。モデルプロバイダーの設定も必要。

## 実行条件

- READMEは新しい Python 3.11 仮想環境を指定。 .env.example を .env にコピーし、プロバイダー設定を記入する。Azure OpenAI の例ではエンドポイントと API キー、または Entra ID/AAD 設定を使用する。音声では VWS_REAPER_SOUNDFONT を設定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従い python3.11 -m venv .venv で環境を作り、仮想環境を有効化して python -m pip install -r requirements.txt を実行する。対象領域の追加依存を導入し、.env を設定する。python cli.py domains で領域を列挙し、python cli.py validate-domain --domain web で確認する。実行例は python cli.py agent --domain web --task "Build a one-page landing site" --model gpt-5.4 --reasoning low --max-iter 40。出力先は demo/<domain>/。

## 変更履歴

- 2026-12-25: 初回登録
