---
name: "natural-slides"
genre: "prompt-design"
url: "https://github.com/yoshitakagiii/natural-slides"
repo: "yoshitakagiii/natural-slides"
stars: 58
forks: 6
open_issues: 0
size_kb: 89
language: "unknown"
created: "2026-11-14"
updated: "2026-11-24"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 25
commit_cadence: "monthly"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/tetumemo/status/2123534846693880118"]
fetched_at: "2026-12-25T05:45:41.434973+00:00"
---

# natural-slides

## 出来ること

- 日本語スライドの構成、図解、配色、文章表現をルール化するClaude向けスキル。作者は太い枠線、番号付き要点、図解の選択表、16:9の資料構成を説明している。Canva連携時はイラストを取り込む手順もある。

## 目的・背景

- 営業資料や提案書などで、均等な3カラムや箇条書きの羅列を避け、資料の種類に応じて強・中・静のページを配置する。作者は18枚の試作資料で図の型を検討したと述べている。

## 依存関係

- Claudeのスキル対応環境を使用する。CanvaのアカウントとClaudeへのコネクタ接続はイラスト利用時の条件。nihongoとnatural-japaneseは任意。フォントや生成イラストの利用条件は各提供元に従う。

## 実行条件

- Claudeチャットでリンクから導入する場合は「クラウドでコードを実行」と「外部ネットワークへの通信を許可」を有効にする。Canva画像取得にはexport-download.canva.comへの接続が必要。Claude Codeではユーザー単位またはプロジェクト単位で配置できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 日本語スライドの文章作成を対象とするClaude向けスキル。（出典: https://github.com/yoshitakagiii/natural-slides）

## 最短手順

- ClaudeチャットでREADME記載のリポジトリURLと「のスキルを使えるようにして」を送信し、「Skillsを保存」を選ぶ。資料作成を依頼したら、初回のブランド設定を指定するか既定値を使う。Claude Codeではskills/natural-slidesを~/.claude/skills/へコピーする方法も記載されている。

## 変更履歴

- 2026-12-25: 初回登録
