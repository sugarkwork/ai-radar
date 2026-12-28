---
name: "NVIDIA G-Assist Plugins"
genre: "agent-framework"
url: "https://github.com/NVIDIA/G-Assist"
repo: "NVIDIA/G-Assist"
license: "unknown"
stars: 258
language: "C"
created: "2025-01-16"
updated: "2026-09-30"
forks: 44
open_issues: 18
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 5924
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/RealMarvelX/status/2125111281015218606"]
fetched_at: "2026-12-27T23:51:17.540394+00:00"
---

# NVIDIA G-Assist Plugins

## 出来ること

- READMEによると、G-AssistはRTX GPU上でローカル動作する実験的なAIアシスタントで、音声またはテキストのコマンドからPC設定や一部周辺機器の操作などを行う。プラグインで機能を追加でき、Python、C++、Node.js向けSDKが案内されている。これらはREADMEに記載された機能説明で、独立した動作確認ではない。

## 目的・背景

- G-Assistの機能をコミュニティ製プラグインで拡張するための開発資料。READMEは、システム操作、ゲーム・アプリ連携、外部サービス連携などのプラグイン例を挙げている。

## 依存関係

- README記載のPython開発手順ではPython 3.x、pip、インストール済みのG-Assistコアサービスが必要。

## 実行条件

- READMEはRTX GPU上でのローカル動作を説明している。Pythonプラグインの例はPython 3.xとG-Assistコアサービスを前提とする。対応OSや必要なGPUの具体的な型番・最低要件は、提示されたREADME本文からは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのPython例では、`api/bindings/python`へ移動して`pip install .`を実行し、`from rise import rise`から`rise.register_rise_client()`で接続を初期化、`rise.send_rise_command("What is my GPU?")`でコマンドを送信する。プラグイン例では`gassist_sdk.Plugin`を作成し、`@plugin.command(...)`でコマンド関数を登録して`plugin.run()`を呼び出す。README掲載の手順であり、実行確認はしていない。

## 変更履歴

- 2026-12-28: 初回登録
