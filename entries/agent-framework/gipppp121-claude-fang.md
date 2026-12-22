---
name: "Claude Fang"
genre: "agent-framework"
url: "https://github.com/Gipppp121/claude-fang"
repo: "Gipppp121/claude-fang"
license: "MIT"
stars: 2
language: "Python"
created: "2026-12-21"
updated: "2026-12-21"
forks: 0
open_issues: 0
commits_30d: 22
commit_cadence: "daily"
commits_90d: 22
size_kb: 515
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/RealMarvelX/status/2135301009375154198"]
fetched_at: "2026-12-22T12:48:38.950994+00:00"
---

# Claude Fang

## 出来ること

- READMEによると、ノートから主張・URL・GitHubリポジトリ・arXiv引用を抽出し、監査結果をVERIFIED、STALE、BROKEN、UNCHECKEDに分類してMarkdownに出力する。GitHub、arXiv、Hacker News、RSS/Atomの検索と、Webページからの文章抽出にも対応する。夜間実行用のcron・launchd設定を生成する。これらの分類はツールの判定であり、主張の真実性を保証するものではない。

## 目的・背景

- 更新されるAPI文書や論文と、ローカルに保存したノートの情報との差を調べるためのツール。作者はClaude Code向けのスキルとCLAUDE.md用ルールを同梱すると説明している。検索用の有料APIキーは不要とされる。

## 依存関係

- READMEではPython標準ライブラリのみを使用し、外部Python依存なしとしている。検索・取得・ライブ監査では外部サービスへのネットワーク接続が必要。Claude Code連携を使う場合はClaude Codeが必要。

## 実行条件

- Python 3.10以上。直接実行する場合はpython3 -m claude_fang.cliを使用できるとREADMEに記載されている。定期実行設定はcronまたはmacOSのlaunchd向け。OS全般の対応範囲はREADMEでは明示されていない。ライセンスはMIT。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従い、git clone https://github.com/Gipppp121/claude-fang.git で取得し、cd claude-fang の後に pip install -e . を実行する。次に claude-fang init /path/to/your-vault --append-claude-md で設定を作成する。claude-fang scan /path/to/your-vault で抽出し、claude-fang audit /path/to/your-vault --live --out raw/audit-latest.md で監査結果を保存する。定期実行用の設定行は claude-fang nightly /path/to/your-vault --hour 3 --format cron で表示する。macOSでは --format launchd を指定できる。設定生成後の登録手順はREADMEに明記されていない。

## 変更履歴

- 2026-12-22: 初回登録
