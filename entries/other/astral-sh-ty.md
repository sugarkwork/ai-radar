---
name: "ty"
genre: "other"
url: "https://github.com/astral-sh/ty"
repo: "astral-sh/ty"
license: "MIT"
stars: 20747
language: "Python"
created: "2025-05-02"
updated: "2026-12-22"
forks: 373
open_issues: 1088
commits_30d: 68
commit_cadence: "daily"
commits_90d: 100
size_kb: 9113
archived: false
flags: ["unverified"]
risk_notes: "READMEの速度比較（mypyおよびPyright比10〜100倍）はプロジェクト側の主張であり、独立測定ではない。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/hsianghui/status/2133683070402502909"]
fetched_at: "2026-12-24T23:45:41.233935+00:00"
---

# ty

## 出来ること

- Pythonコードの型チェックを行い、診断を提示する。Language Serverはコードナビゲーション、補完、コードアクション、自動import、inlay hints、ホバー時のヘルプなどを提供し、VS Code・PyCharm・Neovim等のエディター連携が案内されている。

## 目的・背景

- AstralによるRust製のPython型チェッカーおよびLanguage Server。READMEはmypyとPyrightより10〜100倍高速と主張しているが、この比較は独立測定として確認されていない。

## 依存関係

- READMEの最短実行例はuvxを使う。PyPI経由のインストールはPython 3.8以降を使用でき、standalone installerはPython不要と記載されている。

## 実行条件

- READMEによると、型チェック対象のPythonは3.10以降を公式サポート。Python 3.7〜3.9も指定可能だが、標準ライブラリスタブ不足により誤検出または見逃しが起こり得る。対象コードのPythonバージョンとty自体のインストールに使うPythonバージョンは独立している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- uvx ty check

## 変更履歴

- 2026-12-24: 初回登録
