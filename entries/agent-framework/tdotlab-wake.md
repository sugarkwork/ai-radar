---
name: "Wake: Notes & Journal"
genre: "agent-framework"
url: "https://github.com/tdotlab/wake"
repo: "tdotlab/wake"
license: "MIT"
stars: 11
language: "Python"
created: "2026-11-18"
updated: "2026-12-23"
forks: 3
open_issues: 0
commits_30d: 11
commit_cadence: "weekly"
commits_90d: 25
size_kb: 308
archived: false
flags: ["unverified"]
risk_notes: "夜間ジャーナルはモデルが要約を作成し、Evidence欄は元記録からスクリプトが作成する。READMEは要約が誤る可能性を明記している。Hermesのジャーナルエージェントはホスト権限と端末を使い、ステージング領域への書き込み制限はOSサンドボックスではなく指示による。資格情報のパターンベースのマスキングは秘密情報を見落とす可能性がある。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2124714583269015935"]
fetched_at: "2026-12-27T08:39:51.124190+00:00"
---

# Wake: Notes & Journal

## 出来ること

- エージェントが共通で参照・更新するObsidian向けMarkdown vaultを作成する。任意で、HermesまたはClaude Codeの前日の会話から日次ジャーナルを生成し、元会話の引用をEvidence欄に記録する。vaultのみ、ジャーナルのみ、または両方を利用できる。

## 目的・背景

- 複数のエージェントで共有する記憶を、通常のMarkdownファイルとして保管し、Obsidianで人が閲覧・編集できるようにする。知識メモと会話記録に根拠となる引用を添え、エージェントの要約を元記録と照合できる構成。

## 依存関係

- README記載の要件はPython 3.11以上と、vault同期用のgit。Windowsではpipがtzdataをインストールする。Claude Codeのジャーナルにはログイン済みのclaude CLI、HermesのジャーナルにはHermesのインストールとstate.dbが必要。

## 実行条件

- READMEのstarter vault手順は、リポジトリをcloneし、仮想環境を作ってeditable installした後、`wake init ~/vault --owner "Your Name"`を実行する。vaultのパスは`WAKE_VAULT`で指定できる。Hermesプラグインとして使う場合はMarketplaceから`hermes plugins install wake-notes`、続けて`hermes wake-notes setup`を実行する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ```bash
git clone https://github.com/tdotlab/wake.git
cd wake
python -m venv .venv
.venv/bin/pip install -e .
.venv/bin/wake init ~/vault --owner "Your Name"
```
作成したフォルダをObsidianでvaultとして開き、`WAKE_VAULT`を設定してから、必要なエージェント向けに`wake install-skills --claude --hermes`を実行する。Windowsのpip実行例はREADMEに記載あり。

## 変更履歴

- 2026-12-27: 初回登録
