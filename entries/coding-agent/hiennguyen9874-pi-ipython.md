---
name: "pi-ipython"
genre: "coding-agent"
url: "https://github.com/hiennguyen9874/pi-ipython"
repo: "hiennguyen9874/pi-ipython"
license: "unknown"
stars: 2
language: "TypeScript"
created: "2026-11-16"
updated: "2026-12-25"
forks: 2
open_issues: 50
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 2126
archived: false
flags: ["unverified"]
risk_notes: "READMEはカーネルがサンドボックスではなく、ユーザー権限でファイル操作・プログラム起動・ネットワーク利用を行えると明記。piの通常の権限確認はCell内の操作を検査せず、環境変数の秘密情報もモデルのコンテキストへ出る可能性がある。READMEに記載された機能説明であり、独立した動作検証は未実施。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/GitTrend0x/status/2124035114074046702"]
fetched_at: "2026-12-26T10:16:29.760356+00:00"
---

# pi-ipython

## 出来ること

- モデルが直接呼び出すツールを`ipython`にまとめ、永続Pythonカーネルでコードを実行する。セル間で変数、関数、importが維持され、会話のcompact後もカーネル内の状態が残る。Pythonからファイル読み込み、シェルコマンド、他のpiツール呼び出しができる。

## 目的・背景

- READMEではUnharnessedを参考にした拡張と説明されている。会話コンテキストのcompact後もPythonの実行状態を保持する構成を提供する。

## 依存関係

- pi 1.11.0以降と、PATH上のuvが必要。uvがPythonをダウンロードする。カーネル環境にはrequests、httpx、pyyaml、tomli、python-dotenv、pandas、numpy、scipy、beautifulsoup4、lxml、pydantic、tyro、pillow、matplotlibが含まれる。追加パッケージは`python.packages`で指定できる。

## 実行条件

- カーネルはユーザーアカウントで動作し、ファイルの読み書き・削除、プログラム起動、ネットワーク利用が可能。piの権限確認はCell内部のファイル操作やシェルコマンドを検査しない。Cellごとの確認は`confirmEachCell: true`で設定できる。READMEは不慣れなリポジトリ、信頼できないプロンプトやデータに対してコンテナでpiを実行するよう案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 前提としてpi 1.11.0以降とuvをPATHに用意し、`pi install npm:pi-ipython`で全セッション向けに導入する。プロジェクト限定なら`pi install -l npm:pi-ipython`、設定を変えず一度だけ使う場合は`pi -e npm:pi-ipython`を実行する。GitHubから導入する場合のsourceは`git:github.com/hiennguyen9874/pi-ipython`。

## 変更履歴

- 2026-12-26: 初回登録
