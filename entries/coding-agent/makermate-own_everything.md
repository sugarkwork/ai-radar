---
name: "Own Everything"
genre: "coding-agent"
url: "https://github.com/makermate/own_everything"
flags: ["unverified"]
risk_notes: "READMEでは初回リリースをmacOSでテスト済み、Linux手順はエンドツーエンド未実行としている。例の基板の重量は一部推定値で、発注前に設計ページの未解決項目を確認するよう記載されている。"
repo: "makermate/own_everything"
stars: 65
forks: 12
open_issues: 0
size_kb: 33059
language: "HTML"
created: "2026-12-16"
updated: "2026-12-20"
archived: false
license: "Apache-2.0"
commits_30d: 4
commits_90d: 4
commit_cadence: "weekly"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/CY160909/status/2133718599403806982"]
fetched_at: "2026-12-24T20:34:16.365630+00:00"
---

# Own Everything

## 出来ること

- ローカルのブラウザー画面でプロジェクトを管理し、Claude Agent SDK経由のClaudeまたはCodexエージェントにCAD作成を依頼する。READMEによると、エージェントはPythonのCadQueryでCADを書き、検査を実行する。部品の製造方法や仕入先・価格、図面、組立ガイドもプロジェクトで扱う。

## 目的・背景

- 設計したい物の要件を送り、3Dモデルから検査、製造・調達用情報、組立ガイドまでを揃えることを目指す。READMEには折りたたみ式電動ボードのサンプルが含まれる。サンプルの設計ページには未解決の検査・応力ケース・部品確認が残る場合があるため、注文前に状態を確認するよう案内されている。

## 依存関係

- CAD環境にはPython 3.12とrequirements.txt記載の依存パッケージが必要。READMEではCAD環境のインストール容量を約1.7 GBとしている。エージェントにはClaude Agent SDK、またはCodex CLIを使う。PDF処理、ブラウザー検査などにはPoppler、Chrome/Chromium、Node.js 22以降なども用途に応じて必要。

## 実行条件

- ダッシュボード部分はPython 3.9以降で起動でき、追加インストールなしとREADMEに記載。READMEのエージェント設定例はPython 3.12環境を使用する。Claude利用には利用者自身のAnthropic APIキーが必要。CAD依存関係はmacOS Apple siliconでテスト済みで、Linux x86-64にもインストール可能と記載されるが、Linuxでの一連の動作は未テスト。Intel MacとLinux arm64ではREADME記載の依存パッケージが利用できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneし、`python3 v10/work/serve.py`でダッシュボードを起動する。CAD用とエージェント用のPython 3.12仮想環境を作成し、それぞれ`requirements.txt`と`claude-agent-sdk==0.2.190`をインストールする。Claude利用時は`ANTHROPIC_API_KEY`を設定する。Codex利用時はCodex CLIをインストールしてサインインする。

## 変更履歴

- 2026-12-24: 初回登録
