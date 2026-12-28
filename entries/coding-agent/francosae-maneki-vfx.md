---
name: "maneki-vfx"
genre: "coding-agent"
url: "https://github.com/francosae/maneki-vfx"
repo: "francosae/maneki-vfx"
license: "MIT"
stars: 147
language: "GDScript"
created: "2026-11-29"
updated: "2026-11-29"
forks: 11
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 19090
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/nagi_aiwatch/status/2130942360851026141"]
fetched_at: "2026-12-28T17:03:44.390092+00:00"
---

# maneki-vfx

## 出来ること

- READMEによると、Godot 4向けに2D・3DのゲームエフェクトをJSONで記述し、GLSLへコンパイルする。コーディングエージェントに自然文で効果を依頼するか、JSON仕様を直接用いて作成できる。例ではタイムライン上のレイヤー、形状・色・発光、時間変化、ヒットストップや画面揺れを指定している。READMEには63個の作例と12種類のスタイルが掲載されている。

## 目的・背景

- ゲーム内VFXの作成をエージェント経由で行うためのGodotアドオン。READMEは、キャラクターのボーンや身体上の点に追従する効果や、ゲーム画面のスクリーンショットに見た目を合わせる利用例も説明している。これらはREADME記載の機能・作例であり、独立した実機検証ではない。

## 依存関係

- README記載の導入先はGodotプロジェクト。初回にエフェクトを依頼すると、エージェントがGodotアドオンをプロジェクトへ導入してテスト効果をレンダリングすると説明されている。

## 実行条件

- READMEではGodot 4.7以降、ディスプレイ、GPU、POSIXシェルが必要とされる。WindowsではGit Bashを使う。Claude Code、Codex、Gemini CLI、Cursor、GitHub Copilot、OpenCodeなどの導入方法が記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内に従い、利用するエージェント向けのコマンドでマーケットプレイスまたは拡張機能を追加し、プロジェクト内に導入する。導入後、自然文でエフェクトを依頼するか、Claude Codeでは例として`/maneki-vfx:vfx-new toon sword slash in blue, 3D`を実行する。Godot 4.7以降、ディスプレイ、GPU、POSIXシェル（WindowsではGit Bash）が必要。

## 変更履歴

- 2026-12-28: 初回登録
