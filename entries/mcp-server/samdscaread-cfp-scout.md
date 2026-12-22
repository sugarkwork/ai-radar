---
name: "CFP Scout"
genre: "mcp-server"
url: "https://github.com/SamDScaread/cfp-scout"
repo: "SamDScaread/cfp-scout"
stars: 0
forks: 0
open_issues: 0
size_kb: 110
language: "Python"
created: "2026-11-09"
updated: "2026-11-16"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 7
commit_cadence: "monthly"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/SamDScareadreal/status/2121977419666215299"]
fetched_at: "2026-12-21T11:51:59.899668+00:00"
---

# CFP Scout

## 出来ること

- 著者の説明では、WikiCFPの募集検索、会議情報取得、ICORE順位照会、公式サイトでの締切確認、締切変更の監視ができる。締切確認では証拠URLを再取得し、日付を確認できない場合はdeadlineを返さない。主要論文トラック以外の締切はget_callのdate_linesを確認する。

## 目的・背景

- WikiCFPにはAPIがなく、掲載情報が古くなることがあるため、エージェントから型付きツールとして利用し、会議公式サイトの締切と照合する設計。WikiCFPとICOREの収録範囲には限界があり、会議の信頼性は判定しない。

## 依存関係

- uv、git、TinyFish APIキーが必要。TinyFishのFetch、Agent、Search、Monitorを用途に応じて使用する。AgentやMonitorを使う操作には料金が発生する。

## 実行条件

- MCP通信はstdio。Claude Code、Claude Desktop、Cursorなどのローカルクライアント向け。リモートURLのみを受け付けるクライアントには別途ブリッジかホスティングが必要。verify_deadlineは最大2分かかる場合があり、中断しても課金されるとREADMEは説明している。OS別の対応条件は不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. uvとgitを用意し、TinyFish APIキーを取得する。
2. TINYFISH_API_KEYを環境変数に設定する。
3. Claude Codeのプロジェクトの.mcp.jsonに、cfp-scoutのcommandをuvx、argsを["--from", "git+https://github.com/SamDScaread/cfp-scout", "cfp-scout"]、envを{"TINYFISH_API_KEY": "${TINYFISH_API_KEY}"}として追加する。
4. 設定ファイルをコミットしない。必要ならuvx --from git+https://github.com/SamDScaread/cfp-scout cfp-scout-healthで状態を確認する。

## 変更履歴

- 2026-12-22: 初回登録
