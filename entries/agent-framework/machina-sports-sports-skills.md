---
name: "sports-skills"
genre: "agent-framework"
url: "https://github.com/machina-sports/sports-skills"
repo: "machina-sports/sports-skills"
license: "MIT"
stars: 288
language: "Python"
created: "2026-02-16"
updated: "2026-12-26"
forks: 44
open_issues: 1
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 13368
archived: false
flags: ["unverified"]
risk_notes: "第三者データの利用条件は各提供元に従う必要があり、商用利用や再配布の権利はREADMEから確認できない。READMEは利用を個人・教育・研究目的としている。予測市場データは鮮度・流動性等の注意が必要。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/GitTrend0x/status/2132438087057674303"]
fetched_at: "2026-12-26T19:02:55.093849+00:00"
---

# sports-skills

## 出来ること

- スポーツのスコア、統計、ニュース、予測市場データ向けのAgent SkillsとPython SDKを提供する。READMEは、公開の読み取り専用ツールはアカウント不要と説明している。専用スキルやCLIがある競技・用途と、参照資料のみのカバレッジが分かれている。

## 目的・背景

- Agentからスポーツ関連の公開データを読み取るためのスキル群とSDKをまとめたリポジトリ。READMEは、スポーツデータ自体の所有・ライセンス・再配布は行わず、各データ提供元の規約に従うよう記載している。MITライセンスはリポジトリ内コードに適用され、基礎データには適用されない。

## 依存関係

- PythonパッケージはPython 3.9.10以上。MCPサーバー利用時はPython 3.10以上で、`sports-skills[mcp]`をインストールする。Agent Skillsの導入には`npx skills`、Claude Code・Codex・Gemini CLI向けには各CLIのプラグインまたは拡張機能の導入手順が記載されている。

## 実行条件

- 公開読み取りツールはアカウント不要とREADMEに記載。記録・再生機能では`SPORTS_SKILLS_REPLAY`と`SPORTS_SKILLS_REPLAY_DIR`を設定する。記録されていない要求は再生時に`replay_miss`で失敗する。第三者データの規約や共有条件は提供元ごとに確認が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例: `pip install sports-skills`の後、`sports-skills nba get_scoreboard --date=2026-01-01`を実行する。Agent Skillsだけを追加する例は`npx skills add machina-sports/sports-skills`。これらはREADMEに記載された手順であり、ここでは実行確認していない。

## 変更履歴

- 2026-12-26: 初回登録
