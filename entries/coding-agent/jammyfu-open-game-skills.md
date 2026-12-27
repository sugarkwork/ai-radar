---
name: "open-game-skills"
genre: "coding-agent"
url: "https://github.com/jammyfu/open-game-skills"
repo: "jammyfu/open-game-skills"
license: "MIT"
stars: 32
language: "Python"
created: "2026-09-12"
updated: "2026-11-15"
forks: 4
open_issues: 2
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 36
size_kb: 61126
archived: false
flags: ["unverified"]
risk_notes: "作者のREADMEは、LLMによるスキル振り分け精度、エンジン互換性、人間にとってのプレイ可能性、翻訳品質を検証していないと明記しています。掲載されたデモや作例も、独立した実測結果としては扱っていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/awe0_io/status/2137057115026145583"]
fetched_at: "2026-12-27T17:58:12.414242+00:00"
---

# open-game-skills

## 出来ること

- READMEによると、195個のゲーム制作向けスキルをdispatcherから選択して使う構成です。戦闘、アニメーション、ゲームプレイなどの分野別スキルに加え、three.js、PixiJS、Phaser、Cocos、Godot、Unity、Unreal向けのエンジンadapterや独自runtime向けの案内があります。Claude Code、Codex、Cursor、OpenClaw、およびSKILL.mdを読める環境を対象として説明しています。

## 目的・背景

- ゲーム制作の依頼を自然言語で伝え、dispatcherが作業フェーズに応じた専門スキルとエンジンadapterを選ぶためのスキル集です。READMEは、これはゲームruntimeではなくスキルパックだと説明しています。

## 依存関係

- インストーラーの実行にはPython 3.10以上が必要です。READMEは、2DスキニングツールキットについてPython、numpy、Pillowを使用すると説明しています。各スキルや利用するゲームエンジンの追加要件は、ここに提示されたREADME範囲では特定できません。

## 実行条件

- リポジトリをcloneし、`python3 tools/install.py --target <スキルディレクトリ>`で設定済みのエージェント用スキルディレクトリへ導入します。Windowsでは`python`と明示的なパスを使う手順が案内されています。`--dry-run`で導入内容を確認でき、シンボリックリンクが使えない場合は`--copy`を使えます。コピー運用では手動更新が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリをcloneします。 2. Python 3.10以上で`tools/install.py`を実行し、利用するエージェントのスキルディレクトリを`--target`に指定します。 3. エージェントに`skills/SKILL.md`を参照させ、作りたいゲームを自然言語で依頼します。READMEは、dispatcherが各フェーズで最大3つの専門スキルと必要なエンジンadapterを選ぶ想定を示しています。

## 変更履歴

- 2026-12-27: 初回登録
