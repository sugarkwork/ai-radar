---
name: "gbro-cover-design"
genre: "coding-agent"
url: "https://github.com/pyang5166/gbro-cover-design"
repo: "pyang5166/gbro-cover-design"
license: "unknown"
stars: 1063
language: "unknown"
created: "2026-07-15"
updated: "2026-07-15"
forks: 119
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 2121
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/bkdgiffug/status/2122111152263934365"]
fetched_at: "2026-12-20T02:10:01.331831+00:00"
---

# gbro-cover-design

## 出来ること

- READMEによると、記事内容を読み、三段階の質問で希望を確認してから、画像生成に使うカバー画像向けプロンプトを出力する。記事内容に応じたスタイルの提案、タイトル案の生成、10種類の構図スタイル、固定3:4縦長画角に対応すると説明されている。画像生成自体は行わず、プロンプトを生成する。

## 目的・背景

- READMEは、カバー画像のデザインやプロンプト作成を簡単にする目的を説明している。README記載では、oh-my-cover-designを基に、質問を三段階に整理し、スタイルテンプレートを必要に応じて読み込む構成や初回設定案内を加えた。

## 依存関係

- READMEはAPIキー不要としている。画像生成には複数の参考画像入力に対応した外部モデルが必要と説明され、例として即梦/Seedream 4.0、Nano Banana、GPT-Imageを挙げている。画像生成モデルの利用条件や料金はREADMEに記載がない。

## 実行条件

- Claude Code、Codex、およびカスタムSkillに対応するAIエージェント向けとREADMEに記載。Skillディレクトリに完全なリポジトリを配置する必要があり、READMEはreferences/内のテンプレートと例を含めるため全体をcloneするよう案内している。初回設定で人顔参考画像を指定する方法も記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: `git clone https://github.com/pyang5166/gbro-cover-design.git ~/.claude/skills/gbro-cover-design` でSkillを配置する。初回起動時に人顔参考画像の配置方法と、複数参考画像入力に対応する画像生成モデルを確認する。記事内容をエージェントに渡し、構図・タイトル、人顔や追加素材、表情・背景色・字体・文字色について三段階で回答し、出力されたプロンプトを画像生成モデルで使う。

## 変更履歴

- 2026-12-20: 初回登録
