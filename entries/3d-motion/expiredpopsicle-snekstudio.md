---
name: "SnekStudio"
genre: "3d-motion"
url: "https://github.com/ExpiredPopsicle/SnekStudio"
repo: "ExpiredPopsicle/SnekStudio"
flags: ["unverified"]
risk_notes: "作者は配信での使用を報告していますが、独立した動作確認ではありません。READMEにある「最小限のシステム要件」はプロジェクト目標で、実測要件は記載されていません。"
stars: 451
forks: 55
open_issues: 43
size_kb: 185306
language: "GDScript"
created: "2024-09-23"
updated: "2026-12-25"
archived: false
license: "GPL-3.0"
commits_30d: 7
commits_90d: 57
commit_cadence: "weekly"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2123936936201015394"]
fetched_at: "2026-12-26T05:46:15.045028+00:00"
---

# SnekStudio

## 出来ること

- 3D VTuber向けの顔・モデル追跡アプリ。READMEではVRMとVMCへの対応をプロジェクト目標に挙げ、現在利用できるモデル形式はVRM 0.xのみと説明しています。VRM 1.xは深刻な問題が起きる可能性があるとしています。

## 目的・背景

- 作者は、配信で2022年頃から使ってきたソフトを公開したと説明しています。これは作者の報告であり、独立した検証結果ではありません。プロジェクト目標には無料利用、クロスプラットフォーム対応、既存規格への対応、低いシステム要件が含まれています。

## 依存関係

- ソース実行ではGodot 4.7.xを使用し、Python Standaloneとその依存モジュールをエディターの「Python Builds」タブから取得します。再帰的なサブモジュール取得が必要です。

## 実行条件

- GitHub ReleasesにLinux・Windows向けバイナリがあります。ソース実行手順ではGodot 4.7.xを指定しており、新しいバージョンでは動作しない場合があるとREADMEに記載されています。MacOS向けリリースはまだない旨も記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `git clone --recursive https://github.com/ExpiredPopsicle/SnekStudio.git` で取得します。再帰取得を忘れた場合は `git submodule init` と `git submodule update` を実行します。
2. Godot 4.7.xでプロジェクトを開きます。
3. 下部パネルの「Python Builds」タブで、利用するプラットフォーム向けの2つの「Download」ボタンを押します。
4. 右上の「Run Project」で起動します。初回起動ではPythonモジュールの取得に時間がかかる場合があります。
5. 必要ならVRM 0.xモデルを読み込みます。
6. `Esc` →「Modules」→「Mod list...」から「MediaPipeController」を設定し、映像デバイスを選びます。

## 変更履歴

- 2026-12-26: 初回登録
