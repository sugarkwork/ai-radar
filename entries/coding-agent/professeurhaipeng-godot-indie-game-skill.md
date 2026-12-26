---
name: "Godot Indie Game Skill"
genre: "coding-agent"
url: "https://github.com/ProfesseurHaipeng/godot-indie-game-skill"
repo: "ProfesseurHaipeng/godot-indie-game-skill"
license: "MIT"
stars: 3
language: "Python"
created: "2026-07-13"
updated: "2026-07-13"
forks: 1
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 77
archived: false
flags: ["unverified"]
risk_notes: "README記載の検証は作者による報告で、独立した再現確認はしていない。Godot 4.7での検証結果と、Godot実行ファイルがエンジン・画像確認に必要という条件はREADME記載の範囲。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2136809254963331427"]
fetched_at: "2026-12-26T21:01:23.716571+00:00"
---

# Godot Indie Game Skill

## 出来ること

- Godot 4向けのAgent Skill `build-godot-games`は、GDScript作成、シーン構成、仮素材の生成、2D/3D操作、攻撃、敵AI、HUD、ENetの基礎、ヘッドレス確認、スクリーンショット取得、根拠に基づく不具合修正を案内する。付属のPython scaffolderは2Dまたは3Dの実行可能な土台を生成する。READMEには、生成物の操作としてWASDまたは左スティックで移動、SpaceまたはゲームパッドAで攻撃、Rで再開とある。

## 目的・背景

- まず操作、画面サイズ、勝敗条件、受け入れ確認を決め、小さなプレイ可能範囲を作るためのワークフロー。ルールと表示を分け、構造確認、Godot取り込み、ヘッドレス実行、実画面の確認を経てから、内容や見た目を増やす方針を示す。READMEはカード戦闘プロジェクト由来の設計上の教訓を挙げ、同梱コードやアートは含めないと説明している。

## 依存関係

- scaffolderと一部の静的確認にはPythonを使う。エンジン取り込み・実行・画像確認にはローカルのGodot実行ファイルが必要。README記載の初期検証はGodot 4.7を使用。

## 実行条件

- READMEの例では`gh skill preview`と`gh skill install`でCodex向けに導入し、`python3 skills/build-godot-games/scripts/scaffold_game.py`で2D/3D土台を生成する。検査例は`run_qa.py`、`inspect_project.py`、`export_project.py`。Godotがない環境でもPythonのコンパイルや静的QA等はCIで行うが、エンジン・視覚確認にはGodotが必要とされる。

対応言語: 自然言語の入出力対応範囲はREADMEに明記なし。不明。GDScript等の実装言語やREADMEの英語記述から推定しない。（出典: https://github.com/ProfesseurHaipeng/godot-indie-game-skill）
日本語対応: 日本語での指示・生成対応はREADMEに明記なし。不明。（出典: https://github.com/ProfesseurHaipeng/godot-indie-game-skill）

## 最短手順

- 1. READMEの`gh skill install ProfesseurHaipeng/godot-indie-game-skill build-godot-games@v0.2.2 --agent codex --scope user`例で導入する。2. `python3 skills/build-godot-games/scripts/scaffold_game.py ./my-game --dimension 2d --title "My Game"`のように土台を生成する。3. `run_qa.py`で構造・Godot実行を確認し、`--visual --screenshot ./qa/frame.png`で画像を出して目視する。READMEの手順・検証記載に基づく案内であり、この環境での実行はしていない。

## 変更履歴

- 2026-12-26: 初回登録
