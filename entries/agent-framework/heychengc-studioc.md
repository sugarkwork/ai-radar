---
name: "Studio C"
genre: "agent-framework"
url: "https://github.com/HeyChengC/studioc"
license: "unknown"
flags: ["unverified"]
risk_notes: "READMEはMITと表示するが、取得済みGitHubメタデータのライセンス識別値はunknown。音声・画像生成などの外部サービスの利用条件や料金はREADMEだけでは確定できない。合規チェックはプラットフォームの正式審査を保証しない。 GitHub APIでライセンスを確認できていません。"
repo: "HeyChengC/studioc"
stars: 9
forks: 1
open_issues: 0
size_kb: 58807
language: "HTML"
created: "2026-12-12"
updated: "2026-12-20"
archived: false
commits_30d: 89
commits_90d: 89
commit_cadence: "daily"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/KOF97AI/status/2135678320083894572"]
fetched_at: "2026-12-23T13:02:37.831661+00:00"
---

# Studio C

## 出来ること

- 企画、台本、音声、素材、編集、表紙、合規チェック、公開準備の8工程を管理する。逐字タイムラインと素材の出典・許諾台帳を工程間で共有し、問題がある工程へ差し戻す設計。READMEによれば、progress.htmlで進捗や成果物を確認できる。公開準備では対応先のフォーム入力を支援し、公開操作は本人が行う。

## 目的・背景

- 動画制作の各工程を交換可能なSkillとして整理し、手動のファイル受け渡しを減らすことを目指す。studio/1形式を基本に、必要に応じて変換アダプターを利用する。

## 依存関係

- 調整用のengine/studioc.pyはPython標準ライブラリを使用。各Skillには別途ツールやパッケージが必要になる場合があり、doctorで確認する。READMEではフォントやfaster-whisperのモデルファイルは自動取得しないと説明している。

## 実行条件

- READMEはPython 3.10以上と、SKILL.mdに対応するAgentを案内している。Claude Code、Codex、Cursor、OpenClawが例示されている。公開先へのログインや認証は本人が操作する。音声には本人または許諾済みの声を使用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 公式リポジトリを取得し、studioc/を利用するAgentのskillsディレクトリに配置する。
2. 配置先のengine/studioc.pyをPythonでdoctor引数付きで呼び出し、依存関係を確認する。
3. AgentにStudio Cで作る動画の題材、長さ、画面比率、公開先を伝える。
4. 生成されるprogress.htmlで進捗を確認し、台本・完成動画・表紙などの判断と最終公開を本人が行う。

## 変更履歴

- 2026-12-23: 初回登録
