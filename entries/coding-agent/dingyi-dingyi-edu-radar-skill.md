---
name: "edu-radar：教育优惠与 edu 邮箱申请查询 Skill"
genre: "coding-agent"
url: "https://github.com/dingyi/dingyi-edu-radar-skill"
repo: "dingyi/dingyi-edu-radar-skill"
license: "MIT"
stars: 143
language: "Shell"
created: "2026-07-06"
updated: "2026-07-06"
forks: 14
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 794
archived: false
flags: ["unverified"]
risk_notes: "README上の説明に基づく未検証情報。収録記事の最新性や各教育優惠・申請手順の現行有効性、実用性・再現性は独立確認していない。READMEは内容の出典をedumails.cnとしている。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Manorgw/status/2132658149257564224"]
fetched_at: "2026-12-26T11:55:29.227465+00:00"
---

# edu-radar：教育优惠与 edu 邮箱申请查询 Skill

## 出来ること

- 249件の教育優惠・学生割引情報とeduメール申請方法の記事を索引し、製品の優惠の有無、eduメールで利用できる優惠、大学のeduメール申請方法を検索できる。READMEは、出典リンクを添えて収録内容に基づき回答し、情報は時間経過で失効する可能性があると説明している。

## 目的・背景

- 教育優惠とeduメール申請に関する記事を、対応エージェントから自然言語で検索しやすくするSkill。READMEではClaude Code、Codex、ZCode等を利用例として挙げている。

## 依存関係

- README記載の任意の更新スクリプトにはcurlとpython3（beautifulsoup4、lxmlを含む）が必要。Skillの通常の検索実行に必要な依存関係はREADMEに明記されていない。

## 実行条件

- README記載の検索方法はSkillを対応エージェントに導入し、自然言語で質問するかスラッシュコマンドで呼び出す。更新は任意で、macOSのlaunchdを使う週次設定例が掲載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の導入例は `npx skills add dingyi/dingyi-edu-radar-skill`。導入後、対応エージェントに教育優惠またはeduメール申請について質問する。任意で `bash skills/dingyi-edu-radar/scripts/refresh.sh` を実行して増分更新する。

## 変更履歴

- 2026-12-26: 初回登録
