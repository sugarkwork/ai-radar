---
name: "Muse-Engram"
genre: "coding-agent"
url: "https://github.com/lna-lab/Muse-Engram"
flags: ["unverified"]
risk_notes: "投稿者は自作ベンチのスコア向上を報告していますが、独立した実測としては確認していません。README記載の小規模な合成テストでも、広範な推論改善は未確認とされています。"
repo: "lna-lab/Muse-Engram"
stars: 16
forks: 2
open_issues: 0
size_kb: 854
language: "Python"
created: "2026-12-21"
updated: "2026-12-22"
archived: false
license: "MIT"
commits_30d: 7
commits_90d: 7
commit_cadence: "weekly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/Tono_Ken3/status/2135301759723835412"]
fetched_at: "2026-12-23T05:00:29.801705+00:00"
---

# Muse-Engram

## 出来ること

- READMEによると、Muse-Engramはプロジェクトごとの経験をローカルに保存し、対応するチェックが通ったときに確認済みコマンドを記録します。新しいClaude Codeセッションで過去の経験をテキストとして参照できます。READMEは、モデルの重みを変更しないこと、通常構成ではMCPサーバー・スケジューラー・第二のモデル・モデルのダウンロードが不要で、メモリパッケージはCPUで動作すると説明しています。

## 目的・背景

- READMEは、プロジェクト固有の経験を保存・再利用する経路と、凍結されたDeepSeek Engramテーブルを読む別の研究実験を区別しています。公開実装は前者を扱います。README記載の合成テストは小規模で、より広い推論改善は未確認です。

## 依存関係

- Claude Code向けの標準セットアップには、Linux、Python 3.11以降、Git、およびMuseに接続済みのClaude Codeが必要とREADMEにあります。メモリパッケージ自体はCPUで動作するとされています。モデル重みなしで試すデモはGit、Bash、Python 3.11以降とローカルLinuxファイルシステムを使い、`pip install '.[mcp]'`でMCP依存関係を含めてインストールします。

## 実行条件

- READMEのQuickstartは、信頼できるプロジェクト内で仮想環境を作成し、Git URLからインストールして`muse-engram-cc setup`を実行する手順です。その後、新しいClaude Codeセッションを開き、例として`python3 -m unittest discover -s tests`を実行します。少なくとも1件のテストが通り、スイートが`OK`で終わった後、別セッションで実行方法を尋ね、`muse-engram-cc status`で記録と参照回数を確認します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ```bash
python3 -m venv "$HOME/.venvs/muse-engram"
source "$HOME/.venvs/muse-engram/bin/activate"
python -m pip install 'git+https://github.com/lna-lab/Muse-Engram.git'
muse-engram-cc setup
```

新しいClaude Codeセッションでプロジェクトのチェックを実行し、成功後に別セッションから記録された経験を尋ねます。READMEには、デモ用の合成観測を使うモデル重み不要の手順もあります。

## 変更履歴

- 2026-12-23: 初回登録
