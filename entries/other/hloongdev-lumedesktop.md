---
name: "Lume Desktop"
genre: "other"
url: "https://github.com/HloongDev/Lumedesktop"
repo: "HloongDev/Lumedesktop"
license: "AGPL-3.0"
stars: 2961
language: "C++"
created: "2026-10-29"
updated: "2026-12-27"
forks: 217
open_issues: 247
commits_30d: 7
commit_cadence: "weekly"
commits_90d: 38
size_kb: 160498
archived: false
flags: ["unverified"]
risk_notes: "公開範囲は部分的なローカル機能ソースで、完全なクライアント、オンラインサービス、アカウント機能、会員機能、インストーラーは含まれない。README は展示画像が以前の版の参考用と説明しており、投稿にある機能一式や現行クライアントの動作はこの公開ソースから確認できない。個性化材質は Windows 11 25H2 以降のみ対応と記載。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/fhwofjow51260/status/2130646556143710405"]
fetched_at: "2026-12-28T12:55:13.959631+00:00"
---

# Lume Desktop

## 出来ること

- README によると、Dock・ランチャー・トップメニューバー、デスクトップアイコン整理、ウィンドウ吸着、カレンダー・ToDo・リマインダー、ローカル壁紙、画面キャプチャ編集などの機能モジュールの一部ソースを公開。単独ビルドや Windows アプリへの組み込みが可能と説明されています。

## 目的・背景

- Lume Desktop の一部ローカル機能ソースを公開し、モジュールを個別にビルド・テストしたり、Windows アプリへ接続したりできるようにするリポジトリです。

## 依存関係

- README は詳細なビルド要件を BUILDING.md に案内しています。添付README本文だけでは具体的な依存関係を確認できません。

## 実行条件

- README の記載では Windows 向け。ビルド手順は Visual Studio 2022 の x64 開発者コマンドラインで実行します。個性化材質は Windows 11 25H2 以降のみ対応とあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリのルートで Visual Studio 2022 の x64 開発者コマンドラインを開き、`cmake -S native-rebuild -B out -G Ninja -DCMAKE_BUILD_TYPE=Release`、`cmake --build out --parallel 8`、`ctest --test-dir out --output-on-failure` の順に実行します。

## 変更履歴

- 2026-12-28: 初回登録
