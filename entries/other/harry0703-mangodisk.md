---
name: "MangoDisk"
genre: "other"
url: "https://github.com/harry0703/MangoDisk"
repo: "harry0703/MangoDisk"
license: "GPL-3.0"
stars: 6987
language: "Rust"
created: "2026-08-01"
updated: "2026-12-10"
forks: 494
open_issues: 13
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 100
size_kb: 10823
archived: false
flags: ["unverified"]
risk_notes: "README本文が途中で切れているため、インストール手順、依存関係、実行条件、料金・利用条件の詳細は確認できない。"
type: "repo"
added: "2026-12-12"
first_seen: "2026-12-12"
sources: ["https://x.com/ruyi3699/status/2121382601575539131"]
fetched_at: "2026-12-12T19:23:01.206517+00:00"
---

# MangoDisk

## 出来ること

- 公式READMEによると、macOS・Windows・Linuxでストレージを解析・整理するオープンソースツール。システム／アプリ／ブラウザーのキャッシュ、ログ、一時ファイル、Xcodeや開発ツールのキャッシュ、Docker等の再生成可能なビルドキャッシュ、Node.js・Rust・Gradle・Swift・Python等のプロジェクトの依存物・ビルド成果物を確認して整理できると説明されている。Ollama、LM Studio、Hugging Face、ComfyUIのローカルモデルは容量を確認して選択削除でき、削除したモデルを再利用するには再ダウンロードが必要と記載。大容量ファイル・内容が一致する重複ファイルの検出、アプリと残存ファイルの削除、起動項目管理、システム最適化・メンテナンス、CPU・GPU・メモリ・ネットワーク・ディスク等の監視、対象項目の説明AIも挙げられている。

## 目的・背景

- ストレージの使用状況を調べ、キャッシュや再生成可能な開発データなどの整理候補を見つける用途。READMEでは、削除前に候補を確認し、空き容量の見込みを見てから整理できると説明している。重複ファイルでは各グループに少なくとも1つを残す選択方式と記載。これらは公式READMEの機能説明であり、独立した実機評価ではない。

## 依存関係

- README抜粋ではアプリがTauri 2、コアがRustと記載されている。ビルド・実行に必要な追加依存関係は確認できない。

## 実行条件

- READMEはmacOS、Windows、Linux対応を掲げている。具体的なOSバージョン、ハードウェア要件、インストール・実行手順は提供されたREADME抜粋から確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README抜粋に具体的なインストール手順は含まれていない。機能説明上は、ストレージをスキャンし、整理候補と空き容量の見込みを確認してから項目を選んで整理する流れ。個別の手順や実機での再現性は未確認。

## 変更履歴

- 2026-12-12: 初回登録
