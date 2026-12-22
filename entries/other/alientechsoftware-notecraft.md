---
name: "NoteCraft"
genre: "other"
url: "https://github.com/AlienTechSoftware/notecraft"
repo: "AlienTechSoftware/notecraft"
license: "Apache-2.0"
stars: 552
language: "Rust"
created: "2026-10-17"
updated: "2026-12-22"
forks: 86
open_issues: 63
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 155796
archived: false
flags: ["unverified"]
risk_notes: "投稿はv0.0.40を挙げているが、添付READMEでは対象版を特定できない。READMEはWindows/macOSの音声受け入れとハードウェア・モデルの確認が未完了としている。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/KOF97AI/status/2135019839295287784"]
fetched_at: "2026-12-22T07:25:39.989082+00:00"
---

# NoteCraft

## 出来ること

- 公式READMEによると、ノートブック、セクション、ページ、画像、添付ファイルを端末上の通常のフォルダーとファイルとして保存する。READMEはCLI、制御チャネル、MCPサーバーから操作できることも案内している。ページ形式はHTMLまたはCommonMarkで、Mermaid図表の描画にも触れている。これらはREADMEに記載された機能であり、ここでは実機での動作を独立に確認していない。

## 目的・背景

- OneNote風のノート体験を、特定のNoteCraftサーバーやアカウントに依存せず、利用者が選ぶ同期・バックアップ方法で使うことを目指すオープンソースのクリーンルーム再実装として説明されている。READMEはArtCraft等とは独立した第三者プロジェクトと明記している。

## 依存関係

- READMEの音声入力手順はRustのCargoを使う。通常のソースビルドでは`voice`機能を有効にしないとマイク対応がない。音声機能で使う具体的なハードウェアやモデルの要件は、添付READMEの範囲では確定できない。

## 実行条件

- READMEはWindows、macOS、Linux、FreeBSD、Androidでの動作対象を掲げている。ローカルのノートファイルを利用し、同期・バックアップ手段は利用者が選ぶ構成として説明されている。音声入力はLinux・Windows・macOS向けパッケージに含まれるとREADMEにあるが、ハードウェア・モデルおよびWindows/macOSでの音声受け入れ確認は未完了と記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 音声入力を含めてソースからビルドする場合、README記載のコマンドは`cargo build -p notecraft --features voice`。通常の`voice`なしビルドにはマイク対応がない。READMEは、音声認識後に文字起こしを確認してから挿入し、通常のUndoと自動保存を使う流れを案内している。実機での再現確認はしていない。

## 変更履歴

- 2026-12-22: 初回登録
