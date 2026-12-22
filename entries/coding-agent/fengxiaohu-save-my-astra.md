---
name: "Save My Astra"
genre: "coding-agent"
url: "https://github.com/fengxiaohu/save-my-astra"
flags: ["unverified"]
risk_notes: "README に記載されたモデル名が現在の利用環境で選択可能か、設定どおりに子 agent が起動するかは独立確認していない。README は astra-luna の組み合わせを測定対象の仮説として説明しており、コスト削減を実証した結果ではない。"
repo: "fengxiaohu/save-my-astra"
stars: 41
forks: 7
open_issues: 0
size_kb: 153
language: "Python"
created: "2026-09-07"
updated: "2026-09-10"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/RealMarvelX/status/2134193182690676803"]
fetched_at: "2026-12-22T12:30:36.378851+00:00"
---

# Save My Astra

## 出来ること

- Codex の親 agent を `gpt-6-astra`、spawn される子 agent を `gpt-5.6-luna` または `gpt-5.6-terra` に割り当てる設定を導入する。README では Luna を既定 worker、Luna を spawn 許可リストで使えない場合の Terra を代替と説明している。これはリポジトリ作者の説明であり、実環境での動作や費用削減を独立に確認したものではない。

## 目的・背景

- README は、子 agent が親と同じモデルを使い続ける構成を避け、探索・スキャン・並列作業を worker に委ねる目的を示す。標準プロファイル `astra-luna` は親 `gpt-6-astra`（`low`）、子 `gpt-5.6-luna`（`max`）の組み合わせで、作者はこれを最安構成の主張ではなく、導入して測定する仮説としている。

## 依存関係

- README に示された導入手順はリポジトリ内の `scripts/install.sh` と、確認時に `python -m eval verify` を使う。オプションの評価手順では `python -m pip install -e ".[dev]"` を案内している。README に記載のない追加依存関係は確認できない。

## 実行条件

- README は Codex の `~/.codex` 配下に設定を書き込み、既存の `config.toml` と `AGENTS.md` はバックアップすると説明している。導入後は新しい Codex セッションを開始し、子 agent を spawn してモデルを確認する手順を示す。Luna が spawn 許可リストにない場合は `astra-terra` を使う案内がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得した環境で `./scripts/install.sh` を実行する（既定プロファイルは `astra-luna`）。別プロファイルは `./scripts/install.sh --profile astra-terra`、書き込み内容の確認は `./scripts/install.sh --dry-run`。README は続けて `python -m eval verify --profile astra-luna` を案内し、その後、新しい Codex セッションで読み取り専用のリポジトリスキャンを一度 spawn して子 agent のモデルを確認するよう説明している。手順と期待値はREADME記載に基づき、実行検証はしていない。

## 変更履歴

- 2026-12-22: 初回登録
