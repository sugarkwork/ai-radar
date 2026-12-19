---
name: "塔罗手记 · Tarot Notes"
genre: "coding-agent"
url: "https://github.com/daman-ovo-0404/tarot-skill"
repo: "daman-ovo-0404/tarot-skill"
license: "MIT"
stars: 572
forks: 85
open_issues: 2
size_kb: 10333
language: "JavaScript"
created: "2026-03-03"
updated: "2026-12-17"
archived: false
commits_30d: 17
commits_90d: 18
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-19"
first_seen: "2026-12-19"
sources: ["https://x.com/ruyi3699/status/2122033641224093835"]
fetched_at: "2026-12-19T17:14:38.621229+00:00"
---

# 塔罗手记 · Tarot Notes

## 出来ること

- 78枚のイラスト付きタロットデッキと6種類の牌阵を使い、Webブラウザー、ローカルSkill、リモートMCPから牌を引ける。手動で番号を選ぶ方法とプログラムによる抽牌があり、牌阵表示や結果の再生にも対応するとREADMEに記載されている。解釈は質問、伝統的な牌義、正逆位置、牌位、牌同士の関係を軸にする。READMEは用途を娯楽、創作、自己反省としており、重要な決定には実情も考慮するよう案内している。

## 目的・背景

- 牌を引いた後、牌位・正逆位置・カードの絵と伝統的な牌義を手掛かりに、自分の質問を振り返るためのタロットツール。READMEは、表示される解釈は一例であり、質問や注目した細部によって変わると説明している。

## 依存関係

- ローカルSkillの抽牌にはPython 3.8以上と標準ライブラリが必要。牌阵画像の生成にはPillow 9.1以上が必要。READMEでは、ローカルSkillに対応するAgent SkillsとPythonを実行できるクライアントを挙げている。リモートMCPはHTTP MCP対応クライアントが必要で、認証方式は「無」と記載されている。

## 実行条件

- ローカルSkillは、README記載の手順ではリポジトリを取得・展開し、SKILL.mdを含むディレクトリからファイルを技能ディレクトリへコピーする。自選抽牌では2回の対話の間に同じ一時ディレクトリを保持する必要がある。Web版はブラウザーで利用でき、登録不要とREADMEに記載。ローカルSkillのインストールにWebサイトのデプロイやMCP設定は不要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ローカルSkillの場合、リポジトリを取得して展開し、SKILL.mdを含むディレクトリで次を実行する（READMEのmacOS/Linux、Claude Code向け例）。

```bash
DEST="$HOME/.claude/skills/tarot"
mkdir -p "$DEST"
cp -R SKILL.md scripts references assets LICENSE "$DEST/"
python3 -m pip install "Pillow>=9.1"
```

抽牌は、例えば次のコマンドで行う。

```bash
python3 scripts/draw.py --spread three --mode uniform
```

MCPを使う場合は、クライアントに `https://tarot-notes.pages.dev/mcp` をHTTP接続先として設定し、認証方式を「無」にする。Web版は `https://tarot-notes.pages.dev/` を開く。

## 変更履歴

- 2026-12-19: 初回登録
