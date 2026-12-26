---
name: "Three CC0 pixel art game kits"
genre: "link-asset"
url: "https://github.com/spriteai-org/free-cc0-pixel-game-kits"
repo: "spriteai-org/free-cc0-pixel-game-kits"
license: "CC0-1.0"
stars: 1
language: "GDScript"
created: "2026-12-23"
updated: "2026-12-24"
forks: 0
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 22636
archived: false
flags: []
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/dextune/status/2136824364834415017"]
fetched_at: "2026-12-26T22:33:28.732694+00:00"
---

# Three CC0 pixel art game kits

## 出来ること

- 海辺の農場、鍛冶場の前哨地、冬の村をテーマにしたピクセルアート素材キット3種を利用できます。各キットにはキャラクターやアイテム、地形素材が含まれ、Godot用プロジェクト、Unity用インポートファイル、RPG Maker用書き出しがあります。READMEには、農場デモで農夫の経路移動を見たり、操作してクワを振ったりする方法が記載されています。

## 目的・背景

- 素材をゲーム制作に取り込むための配布リポジトリです。READMEによると、画像と17個の効果音はSpriteAI.ioがプロンプトから生成し、Godotデモとツール類の作成にはコーディングエージェントが関与しています。

## 依存関係

- READMEの手順ではGodot 4.3以降で農場を開きます。Unity向けには同梱のUnityインポーターと地形インポーター用スクリプトを使います。RPG Maker向けにはキャラクターPNGを所定のフォルダーへコピーします。

## 実行条件

- 農場デモはGodot 4.3以降で起動し、Project Managerからプロジェクトを開いてF5を押します。操作は矢印キーまたはWASD、クワを振る操作はSpaceです。READMEにはシーン・画像・音声がオフラインで動作するとあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。
素材ライセンス: 配布元は収録ゲーム素材に CC0 1.0 Universal を適用すると明記。（出典: https://github.com/spriteai-org/free-cc0-pixel-game-kits/blob/main/LICENSE）
商用利用: 収録素材は商用ゲームでの利用可。キットの変更・再配布も可と記載。（出典: https://github.com/spriteai-org/free-cc0-pixel-game-kits）
クレジット表記: 収録素材の利用にクレジット表記は不要。（出典: https://github.com/spriteai-org/free-cc0-pixel-game-kits）
対応ファイル形式: 配布物としてPNGシート、Aseprite JSON、効果音、Godotプロジェクト、Unity向けファイル、RPG Maker向けPNGを明記。リポジトリ内のキット別 README.md と LICENSE.txt も案内。（出典: https://github.com/spriteai-org/free-cc0-pixel-game-kits）

## 最短手順

- Godot 4ではProject Managerから `kits/honeybell-seaside-farm/godot-4-template/project.godot` をインポートし、`scenes/farm.tscn` を開きます。Unity 2Dでは同梱のUnityパッケージを一度インポートし、PNG・atlas JSON・`.spriteai`を含むキャラクターフォルダーを `Assets` にコピーします。RPG MakerではキャラクターPNGを `img/characters/` にコピーし、ファイル名先頭の `$` を保持します。

## 変更履歴

- 2026-12-26: 初回登録
