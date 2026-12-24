---
name: "Character Factory — Claude Code skills"
genre: "coding-agent"
url: "https://github.com/luccacerfz/character-factory-skills"
repo: "luccacerfz/character-factory-skills"
license: "MIT"
stars: 60
language: "Python"
created: "2026-11-14"
updated: "2026-12-05"
forks: 4
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 15
size_kb: 327
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 本文に記載した事項。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/Y0urDumble/status/2136159544203939858"]
fetched_at: "2026-12-24T21:30:26.934015+00:00"
---

# Character Factory — Claude Code skills

## 出来ること

- READMEによると、7つのClaude Codeスキルで、キャラクターの1ページブリーフから、デザイン、Blenderでのリギングとクリップ制作、レビュー、FBX出力、Unityへのインポートまでを扱います。複数キャラクターのゲーム内ラウンド構成も対象です。各段階に、ポーズ時のメッシュ伸び、床との貫通、ループ誤差、FBX往復誤差などの数値ゲートが記載されています。これらはREADMEに記された作者側の仕様・実績で、独立した動作確認ではありません。

## 目的・背景

- READMEは、キャラクター制作の過程で起きた問題をもとにスキルを作り、各ルールに測定値を添えたと説明しています。手順や数値例を参照できるナレッジとして掲載します。実用性・再現性は未確認です。

## 依存関係

- READMEの導入方法はClaude Codeのプラグインマーケットプレイス経由、またはスキルファイルをプロジェクトの`.claude/skills/`へコピーする方法です。本文ではBlenderをMCP経由で操作し、Unityへのインポートを扱うと説明しています。個別の依存バージョンや追加要件はREADME本文から確認できません。

## 実行条件

- READMEに記載された導入コマンドは`claude plugin marketplace add luccacerfz/character-factory-skills`と`claude plugin install character-factory@character-factory-skills`です。別方法として`plugins/character-factory/skills/*`をプロジェクトの`.claude/skills/`へコピーします。OS、必要なClaude Code・Blender・UnityのバージョンはREADME本文に記載がありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従い、Claude Codeのプラグインマーケットプレイスへ`luccacerfz/character-factory-skills`を追加し、`character-factory@character-factory-skills`をインストールします。コピー方式では、`plugins/character-factory/skills/*`を対象プロジェクトの`.claude/skills/`へ配置します。

## 変更履歴

- 2026-12-24: 初回登録
