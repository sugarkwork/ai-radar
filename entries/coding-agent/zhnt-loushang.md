---
name: "Loushang"
genre: "coding-agent"
url: "https://github.com/zhnt/loushang"
repo: "zhnt/loushang"
license: "Apache-2.0"
stars: 2118
language: "Python"
created: "2026-05-29"
updated: "2026-12-30"
forks: 330
open_issues: 45
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 69757
archived: false
flags: ["unverified"]
risk_notes: "初期開発段階。README記載の機能・効果は作者側の説明で、独立した動作確認は未実施。利用には選択したプロバイダーの認証情報が必要。"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/hsianghui/status/2138226224673739153"]
fetched_at: "2026-12-30T23:24:55.527980+00:00"
---

# Loushang

## 出来ること

- ソフトウェア開発向けのCLIおよびターミナル作業環境 `loushang code` を提供する。READMEでは、モデルルーティング、永続セッション（再開・分岐・エクスポート・診断）、組み込み・設定可能なツール、プロジェクト単位の拡張フック・カスタムツール・動的リソース・コマンドを挙げている。`loushang.ai` SDKはモデルレジストリ、ストリーミング、ツール呼び出し、コスト補助機能を提供すると説明されている。

## 目的・背景

- 複雑な作業でコンテキスト喪失、再開困難、ツール管理、結果検証が課題になるとして、メソッド、工程、役割、ツール、セッション、成果物を実行時オブジェクトとして扱い、作業の復旧・監査・納品を支えることを目指すとREADMEに記載。これはプロジェクト側の目的・説明であり、効果を独立に確認したものではない。

## 依存関係

- ソースからの開発実行にはPython環境と `uv` を使い、READMEの手順では `uv venv` と `uv pip install -e ".[dev]"` を実行する。オンラインで最初のプロンプトを使う前に、選択したプロバイダーの認証情報を設定する。具体的なPython対応版や各依存パッケージの詳細は、提示されたREADME本文からは確認できない。

## 実行条件

- READMEが推奨するのはソースからの実行。仮想環境を作成して開発モードでインストール後、`loushang --help`、`loushang --list-models`、`loushang --list-commands` などを実行する。プロバイダー認証情報の設定方法はGetting Started文書を参照するよう案内されている。OS別の対応条件はREADME本文に明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ```bash
git clone https://github.com/zhnt/loushang.git
cd loushang
uv venv .venv
source .venv/bin/activate
uv pip install -e ".[dev]"
loushang --help
```
オンラインでプロンプトを実行する前に、利用するプロバイダーの認証情報を設定する。READMEでは `make bootstrap` も案内し、`make install` ターゲットはなく、ローカル開発には `make bootstrap`、バイナリのローカルインストールには `make install-binary` と説明している。

## 変更履歴

- 2026-12-30: 初回登録
