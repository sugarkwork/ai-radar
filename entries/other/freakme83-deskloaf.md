---
name: "DeskLoaf"
genre: "other"
url: "https://github.com/freakme83/deskloaf"
repo: "freakme83/deskloaf"
license: "MIT"
stars: 34
language: "Swift"
created: "2026-12-06"
updated: "2026-12-09"
forks: 5
open_issues: 1
commits_30d: 12
commit_cadence: "weekly"
commits_90d: 12
size_kb: 24658
archived: false
flags: ["unverified"]
risk_notes: "公式に保守される実行環境はmacOSです。Windows向けのC#・WPF移植は実験的なコミュニティ版で、公式保守対象ではありません。AIツールで生成したキャラクターの似姿や利用可能なアニメーションは保証されないとREADMEに記載されています。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/dextune/status/2136250822434721839"]
fetched_at: "2026-12-25T13:47:46.727401+00:00"
---

# DeskLoaf

## 出来ること

- macOS上で動くデスクトップペットアプリと、独自キャラクター制作のためのツールキット。付属のデモ猫Yokoのアニメーションを試せます。独自キャラクターはペットの写真または文章の説明から制作する案内があり、基本のアニメーションは座った状態の待機、左歩き、右歩きです。立ち上がり・座る遷移や追加ポーズは任意です。

## 目的・背景

- 付属キャラクターを試すか、制作スキルに沿って別のデスクトップペットを作るためのリポジトリです。キャラクター用アニメーションの準備とアプリの実行は別工程で、アプリ自体はAIなしでローカル実行できます。

## 依存関係

- README記載のmacOSビルド手順では、Xcode Command Line ToolsとPython 3.10以上を使用します。Python依存パッケージは`tools/requirements.txt`からインストールします。

## 実行条件

- 公式の試用・ビルド条件はmacOS 13以上、Xcode Command Line Tools、Python 3.10以上です。手順は現在のMacアーキテクチャ向けのローカル署名ビルドで、notarized（公証済み）の配布アプリではありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリ内で仮想環境を作成し、依存関係を入れてからアプリをビルドします。

```sh
python3 -m venv .venv
.venv/bin/python -m pip install -r tools/requirements.txt
DESKLOAF_PYTHON="$PWD/.venv/bin/python" bash app/build.sh
open app/.build/DeskLoaf.app
```

起動後、メニューバーのDemo Modeで付属アニメーションを確認できます。独自キャラクター制作は`SKILL.md`を参照します。

## 変更履歴

- 2026-12-25: 初回登録
