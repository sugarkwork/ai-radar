---
name: "live-weights"
genre: "model-serving"
url: "https://github.com/Aero-by-AI/live-weights"
repo: "Aero-by-AI/live-weights"
license: "AGPL-3.0"
stars: 338
language: "Python"
created: "2026-12-21"
updated: "2027-01-02"
forks: 43
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 73205
archived: false
flags: ["unverified"]
risk_notes: "実験的なソフトウェア。公式READMEによれば現時点の動作例はAMDマシン上のQwen4-35B-A3Bで、対応エンジンはGufoとllama.cpp（llama-server）。サーバーはrootで動作し、別プロセスのメモリへ書き込むため、READMEは信頼できるネットワーク内にポートを限定するよう警告している。記載された動作・評価は作者の報告で、独立検証はしていない。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/hsianghui/status/2139239937480573022"]
fetched_at: "2027-01-02T12:24:57.423718+00:00"
---

# live-weights

## 出来ること

- ローカルLLMを実行したまま重みの値を編集し、編集後に再度質問して変化を確認できる。READMEによれば再読み込みや再学習は不要で、編集をエクスポートしない限りディスク上のモデルファイルは変更されない。編集したテンソルを元のファイルから復元する機能や、GGUFへの編集書き出しも説明されている。対応エンジンはGufoとllama.cpp（llama-server）。

## 目的・背景

- チェックポイントを編集・変換・量子化して再ロードする代わりに、すでにロード済みのモデルの重みを変更して仮説を試すためのツール。READMEは探索的実験として位置づけ、測定・対照・限界とともに結果を記述するとしている。機能や試験結果に関する記述はREADMEにある作者の説明・報告であり、独立検証ではない。

## 依存関係

- READMEで明記されている対応エンジンはGufoとllama.cpp（llama-server）。Gufoをデバッガー機能と使うには `engine/gufo-debugger` のパッチを適用してビルドする必要がある。これ以外の依存関係は添付READMEから確認できない。

## 実行条件

- READMEはLinux対応、Python 3、GGUF形式、実験的ステータスと記載している。現時点の動作例としてQwen4-35B-A3Bを1台のAMDマシンで実行したと説明している。サーバーはrootで動作し、別プロセスのメモリへ書き込むため、READMEは信頼できるネットワーク内にポートを限定するよう警告している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick startに従い、実行中のローカルLLMに接続して質問し、Weight editorでテンソルの値を変更してもう一度質問する。編集を元に戻す場合はモデルファイルから復元し、変更を保持する場合は編集済みテンソルをGGUFへエクスポートする。添付READMEの本文にはQuick startの具体的なコマンドが含まれていないため、コマンドや未提示の設定値は記載していない。

## 変更履歴

- 2027-01-02: 初回登録
