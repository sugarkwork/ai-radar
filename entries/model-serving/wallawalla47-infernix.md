---
name: "Infernix"
genre: "model-serving"
url: "https://github.com/Wallawalla47/Infernix"
repo: "Wallawalla47/Infernix"
license: "Apache-2.0"
stars: 388
language: "C++"
created: "2026-10-08"
updated: "2026-12-30"
forks: 53
open_issues: 3
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 148020
archived: false
flags: ["unverified"]
risk_notes: "READMEのベンチマーク値は作者による報告で、独立した実測ではありません。README自身もAI生成部分を含み、完全性や正確性を保証しないと明記しています。実用・再現性は未確認です。"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/ai_hakase_/status/2138173496706392297"]
fetched_at: "2026-12-30T13:53:10.868806+00:00"
---

# Infernix

## 出来ること

- READMEでは、単一のNVIDIA RTX 5090上でエージェント向けワークロードを実行するC++/CUDA推論エンジンと説明されています。モデルをローカルで実行し、OpenAI互換・Anthropic互換のAPIを提供するとしています。

## 目的・背景

- READMEによると、NInferからフォークして開発が始まり、NInferの`.ninfer`成果物と独自の`.infernix`ファイルを読み込みます。作者は趣味の開発であり、フォーク後の追加内容とREADMEの大部分にAIを使用したため、完全または正確とは限らないと記載しています。

## 依存関係

- READMEの確認できた範囲では、依存ライブラリの一覧は確認できません。

## 実行条件

- README記載のWindows向け配布版は、NVIDIA RTX 50シリーズGPUとNVIDIAドライバー580以降が必要で、CUDA Toolkitは不要です。ZIP内のDLLを実行ファイルの隣に置く必要があります。LinuxとWSL2も動作するとREADMEは述べています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順では、GitHub Releasesから`infernix-<version>-windows-x64.zip`を取得して展開し、`infernix-launcher.exe`を起動します。ランチャーのDiscoverでモデルを選びDownload、ModelsでLoadします。

## 変更履歴

- 2026-12-30: 初回登録
