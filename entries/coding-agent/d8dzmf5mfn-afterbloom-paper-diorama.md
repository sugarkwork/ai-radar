---
name: "Afterbloom Paper Diorama"
genre: "coding-agent"
url: "https://github.com/d8dzmf5mfn/afterbloom-paper-diorama"
repo: "d8dzmf5mfn/afterbloom-paper-diorama"
license: "unknown"
stars: 110
language: "Lua"
created: "2026-12-28"
updated: "2027-01-01"
forks: 4
open_issues: 0
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 37951
archived: false
flags: ["unverified"]
risk_notes: "ライセンスはGitHub APIでunknown。ハードウェア性能とネイティブAsepriteでの動作はREADME上で未検証。READMEにはPaper TownのLinux参照環境での検証結果が記載されているが、独立した実測とは区別する。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/dextune/status/2137805831756218845"]
fetched_at: "2027-01-01T01:14:38.120840+00:00"
---

# Afterbloom Paper Diorama

## 出来ること

- Godot 4.7.2で動く小さなアイソメトリック街づくりサンプルを実行できる。READMEは、家や道路の配置、接続経路の表示、編集の取り消し、照明変更の操作を案内している。リポジトリには8種類の独立したスキルがあり、ドット絵とモデル、色・法線・発光マップ、地形とシェーダー、反射、UI、建設ワークフローなどの資料を含む。

## 目的・背景

- 小さなアイソメトリックの町を作るためのサンプルと制作ガイドを提供する。READMEによると、8つのスキルが最初のピクセル制作からプレイ可能なシーンまでを扱う。

## 依存関係

- Paper Townの実行はGodot 4.7.2を使用。Natural WondersワークショップはPython、Pillow、Lua 5.4、Godot 4.7.2を使用するとREADMEに記載されている。各ワークショップの詳細な依存条件はリンク先資料ごとに異なる可能性がある。

## 実行条件

- Paper Townは`examples/PaperTown/godot/project.godot`をGodot 4.7.2のForward+で開いてF5を押す。README記載のコマンドは`godot --headless --path examples/PaperTown/godot --import`と`godot --path examples/PaperTown/godot`。素材は同梱され、エージェント、プラグイン、追加パックなしでオフライン実行できるとREADMEにある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリまたはキットのルートでGodot 4.7.2を使い、`examples/PaperTown/godot/project.godot`をForward+で開いてF5を押す。README記載の手順ではCottageを選び、川辺に家を2軒配置し、Roadで家と広場を道路で接続する。操作一覧と各ワークショップの手順はREADME内の案内先を参照。

## 変更履歴

- 2027-01-01: 初回登録
