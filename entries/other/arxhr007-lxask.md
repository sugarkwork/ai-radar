---
name: "lxask"
genre: "other"
url: "https://github.com/arxhr007/lxask"
repo: "arxhr007/lxask"
license: "MIT"
stars: 406
language: "Rust"
created: "2026-10-24"
updated: "2026-12-26"
forks: 28
open_issues: 0
commits_30d: 85
commit_cadence: "daily"
commits_90d: 100
size_kb: 5255
archived: false
flags: ["unverified"]
risk_notes: "README記載の性能・ベンチマーク値は作者側の報告で、独立検証は確認できていません。提供されたREADME本文は途中で切れているため、後半の記載は評価していません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/ai_hakase_/status/2125169315544527185"]
fetched_at: "2026-12-28T01:46:12.041222+00:00"
---

# lxask

## 出来ること

- 自然言語の依頼からLinuxコマンドを提案します。READMEによると、提案コマンドをmanページとtldrで照合し、シェル構文も解析して既知の誤りや文書化されていない部分を検出します。確認を通過しても、コマンドが実行できることや意図どおりに動くことの証明にはならないと説明されています。対話はローカルで行う設計です。

## 目的・背景

- 「コマンドを忘れたときに尋ねる」Linuxコマンドアシスタントとして説明されています。任意で導入できるlxask secは、セキュリティツールの文書カタログを使って説明やコマンド提案を行い、ツール自体は実行しないとREADMEに記載されています。

## 依存関係

- READMEにはllama.cpp、GGUF形式のモデル、SQLite形式の文書インデックスが掲げられています。通常利用に必要な追加依存関係の全容は、提供されたREADME本文からは確認できません。

## 実行条件

- README記載の主な対象はglibc 2.28以降の64ビットLinux（x86_64またはARM64）です。CPUで動作し、GPUは不要と説明されています。macOSはソースからビルドする案内があり、生成される回答はLinuxコマンドとされています。必要メモリや速度の数値はREADME上の作者側の説明で、独立測定ではありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順では、GitHub Releasesのinstall.shを取得して `sh install.sh` を実行し、その後 `lxask "find files bigger than 1GB in my home folder"` のように依頼します。インストーラーを使わない場合の手動導入手順と、Nixでの実行・インストール方法も記載されています。

## 変更履歴

- 2026-12-28: 初回登録
