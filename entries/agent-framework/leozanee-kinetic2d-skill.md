---
name: "Kinetic2D Skill"
genre: "agent-framework"
url: "https://github.com/leozanee/kinetic2d-skill"
repo: "leozanee/kinetic2d-skill"
stars: 30
forks: 6
open_issues: 0
size_kb: 79
language: "Python"
created: "2026-12-11"
updated: "2026-12-11"
archived: false
license: "MIT"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2132437957315338287"]
fetched_at: "2026-12-26T17:24:27.342547+00:00"
---

# Kinetic2D Skill

## 出来ること

- キャラクター画像から、レイヤー化したRGBA PNG、骨・メッシュ・物理・表情・口形・ループ動作を含むrig.json、Cubism互換のグループ化PSDを作るエージェント手順とスクリプトを提供する。READMEには、位置合わせ検査、レイヤー分割、リグ監査、Studioへの公開と書き出しの工程も掲載されている。これらの機能・成果の説明はリポジトリ作者による記述で、独立した動作確認ではない。

## 目的・背景

- READMEは、1枚絵を単純に切り抜くと髪や手足の背後が欠ける問題に対し、同じピクセル格子に合わせた下層・表情・口形などの素材を用意し、切り分けとリギングを行う設計だと説明している。5段階の対話型工程に人の確認点と自動チェックを設ける。

## 依存関係

- README記載のPython依存パッケージは pillow、opencv-python-headless、numpy、psd-tools、scipy。画像編集にはNano Banana 3（Gemini画像編集）または利用者が用意するピクセル位置を揃えた素材が必要とされる。Studio連携は推奨の前提として記載されている。

## 実行条件

- Python 3.10以上。READMEは `pip install pillow opencv-python-headless numpy psd-tools scipy` または `uv run` によるスクリプト実行を案内している。Claude Code、Antigravity、Cursor、Codex、skills CLIとの互換性をREADMEが掲げ、手動導入先の例も示している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの推奨導入例は `npx skills add leozanee/kinetic2d-skill`。導入後、エージェントにキャラクター画像を渡して依頼し、ブリーフ確認、素材生成、スライス・リグ作成、公開とビジュアル確認、書き出しの順に進める。スクリプトは `uv run scripts/<name>.py` で実行できるとREADMEにある。

## 変更履歴

- 2026-12-26: 初回登録
