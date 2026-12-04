---
name: "GEO-SEO Claude Code Skill"
genre: "coding-agent"
url: "https://github.com/zubair-trabzada/geo-seo-claude"
repo: "zubair-trabzada/geo-seo-claude"
license: "MIT"
stars: 12001
language: "Python"
created: "2026-02-18"
updated: "2026-11-29"
forks: 1794
open_issues: 32
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 51
size_kb: 440
archived: false
flags: ["unverified"]
risk_notes: "READMEが説明するGEOスコアやAI検索での可視性向上の効果は独立に確認していない。記載の市場統計・相関値もREADME上の主張として扱う。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/dopamine_crypto/status/2126888888786665813"]
fetched_at: "2026-11-30T03:34:29.671301+00:00"
---

# GEO-SEO Claude Code Skill

## 出来ること

- Claude CodeからWebサイトのGEO・SEO分析を実行するスキル。README記載のコマンドには、サイト監査、短時間の可視性確認、AI引用されやすさの評価、AIクローラーのrobots.txt確認、llms.txtの分析・生成、構造化データや技術SEO・コンテンツの分析、Markdown/PDFレポート生成がある。5つの並列サブエージェントによる分析フローも説明されている。

## 目的・背景

- AI検索サービスでの発見性を意識しつつ、従来のSEO基盤も扱うことを目的に掲げる。GEOスコアや可視性向上の有効性について、READMEの説明を独立に検証したものではない。

## 依存関係

- README記載の必要要件はPython 3.10以上、Claude Code CLI、Git。Debian/Ubuntuではpython3-venvも必要とされる。uvとPlaywrightは任意で、uvは依存関係のインストール高速化、Playwrightはスクリーンショット用と説明されている。

## 実行条件

- macOS/Linuxではinstall.sh、WindowsではGit for Windowsに含まれるGit Bashからinstall-win.shを実行する手順が記載されている。WindowsではPowerShell/CMDではなくGit Bashを使用するようREADMEが案内している。Python依存関係は専用の仮想環境 ~/.claude/skills/geo/.venv/ にインストールされると説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick Startでは、macOS/Linux向けに `curl -fsSL https://raw.githubusercontent.com/zubair-trabzada/geo-seo-claude/main/install.sh | bash` を案内している。WindowsではGit Bashで `curl -fsSL https://raw.githubusercontent.com/zubair-trabzada/geo-seo-claude/main/install-win.sh | bash` を実行する手順が記載されている。

## 変更履歴

- 2026-12-04: 初回登録
