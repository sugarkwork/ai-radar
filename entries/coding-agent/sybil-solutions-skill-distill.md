---
name: "skill-distill"
genre: "coding-agent"
url: "https://github.com/sybil-solutions/skill-distill"
repo: "sybil-solutions/skill-distill"
license: "MIT"
stars: 1673
language: "Python"
created: "2026-11-21"
updated: "2026-11-21"
forks: 171
open_issues: 7
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 25
archived: false
flags: ["unverified"]
risk_notes: "READMEではpiとopencodeのアダプターは未テストとされ、opencodeのJSONログにはextract_session.pyのパーサーがまだないと記載。Claude Codeアダプターは作成済みだが、オープンモデルにはAnthropic互換サーバーのANTHROPIC_BASE_URLが必要とされる。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2124465468299677851"]
fetched_at: "2026-12-27T02:15:00.193178+00:00"
---

# skill-distill

## 出来ること

- READMEによると、Claude CodeまたはCodexを教師役として、良い結果が得られたセッションから学生エージェント向けの再利用可能なスキルを作る。学生を新しい開始状態で実行し、参照結果と比較して最初の誤りを見つけ、スキルを修正する。各バージョンを3回試行し、最終的な採用は利用者が結果を確認して判断する。

## 目的・背景

- 良い結果を出した先行セッションの手順をスキルにし、別のエージェント構成でも同じタスクを再現できるか試すための仕組み。READMEでは成果物を、このリポジトリ内のoperator skillと、特定のタスク・モデル・harness向けに作られるproduced skillの2つとして説明している。

## 依存関係

- READMEに記載された要件はtmux、git、Python 3.10以降、および学生harnessの導入とモデル設定。Web結果を扱う場合はplaywrightとpillowをpipで導入し、Chromiumをインストールする手順が示されている。

## 実行条件

- READMEの手順では、skill-distillをClaude CodeまたはCodexのスキルディレクトリへシンボリックリンクして導入する。学生harnessとモデルを事前に設定する。Codex CLIを学生として使う場合はSTUDENT_ARGSにproviderが必要とされ、Claude Codeでオープンモデルを使う場合はAnthropic互換サーバーを指すANTHROPIC_BASE_URLが必要とされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのInstall手順に従ってリポジトリをcloneし、Claude CodeまたはCodexのスキルディレクトリへskills/skill-distillをシンボリックリンクする。成功したセッションの終了時に、対象の学生harnessとモデルを指定して「distill this session into a skill for …」の形式で依頼する。進行中の学生作業はtmux attach -t distill-<task>で確認できるとREADMEに記載されている。

## 変更履歴

- 2026-12-27: 初回登録
