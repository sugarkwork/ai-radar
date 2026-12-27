---
name: "Agentic Engineering Language (AEL)"
genre: "coding-agent"
url: "https://github.com/0xff-ai/ael"
repo: "0xff-ai/ael"
license: "Apache-2.0"
stars: 619
language: "Rust"
created: "2026-12-02"
updated: "2026-12-26"
forks: 39
open_issues: 42
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 5617
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/hsianghui/status/2136909815129739511"]
fetched_at: "2026-12-27T12:41:17.778318+00:00"
---

# Agentic Engineering Language (AEL)

## 出来ること

- `.ael/`にリポジトリの意図、アーキテクチャ、振る舞い、設計判断を記述し、ファイルglob、ASTシンボル、`@ael-label`セクション、テスト検証器でコードと結び付けます。`ael check`は仕様と構文木を照合し、境界違反、シグネチャ変更、アンカー欠落、紐付いたテストの変更を報告するとREADMEにあります。`ael contract <file>`で対象ファイルに適用されるルールや判断を表示し、`ael serve`でWorkbenchを開けます。

## 目的・背景

- READMEは、変化の速いコードベースで人とコーディングエージェントが明確さと厳密さを保って作業できるよう、リポジトリの意図・構成・振る舞い・判断を機械検査可能な形で表すことを目的として説明しています。

## 依存関係

- ソースからビルドする場合、READMEにはWorkbench UIの組み込みにBunが必要とあります。README記載の手順は`bun install --cwd ui`、`bun run --cwd ui build`、`cargo install --path crates/ael-cli`です。

## 実行条件

- README記載では、macOSまたはLinuxにインストールするかDockerで実行できます。WindowsはGitHub Releasesから`ael-x86_64-pc-windows-msvc.zip`を取得する手順が案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick startに沿って、インストール後に対象のGitリポジトリ内で`ael setup`を実行します。表示されたプロンプトをコーディングエージェントに渡し、エージェントが`.ael/`を作成・照合した後、`ael check`で確認します。Workbenchは`ael serve`で起動します。

## 変更履歴

- 2026-12-27: 初回登録
