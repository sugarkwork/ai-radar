---
name: "Lumina SFX"
genre: "coding-agent"
url: "https://github.com/LuminaBench/lumina-sfx"
repo: "LuminaBench/lumina-sfx"
license: "unknown"
stars: 395
language: "TypeScript"
created: "2026-11-21"
updated: "2026-11-28"
forks: 22
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 60
size_kb: 80641
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿本文の効果音数2,853個と、公式READMEの2,882個が一致しません。README記載の2,882個を採用しました。 投稿は編集可能な効果音を2,853個としていますが、READMEは2,882個と記載しています。READMEの要約によると、素材は個人・商用のゲーム、アプリ、動画、デモで使用・改変・公開でき、音声クレジットは不要です。一方、素材コレクションを競合する効果音パック、サンプルライブラリ、学習データセット、エージェントスキルとして再配布することは禁止されています。READMEからコードのライセンス詳細は確認できません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/cutetoxicguy/status/2125643180863586720"]
fetched_at: "2026-12-29T00:12:20.131224+00:00"
---

# Lumina SFX

## 出来ること

- READMEによると、コーディングエージェントが既存の効果音を検索・加工・レイヤー化し、WAVとして書き出したり、ゲームに組み込んだりできます。README記載の編集可能な効果音は2,882個です。これらはREADME上の説明であり、独立した動作確認は行っていません。

## 目的・背景

- READMEは、テキストから音声を生成するモデルに毎回頼る代わりに、既存の音源ライブラリから素材を選び、調整して音を組み立てるツールとして説明しています。

## 依存関係

- READMEのインストール手順では、GitとNode.js 22.20以降を用意し、`npx skills add LuminaBench/lumina-sfx -g`を実行してコーディングエージェントを選びます。依存パッケージの詳細はREADMEに記載されていません。

## 実行条件

- READMEに記載された条件はGitとNode.js 22.20以降です。グローバルインストール後、プロジェクトで新しいエージェントセッションを開いて利用します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. GitとNode.js 22.20以降を用意します。
2. `npx skills add LuminaBench/lumina-sfx -g`を実行し、利用するコーディングエージェントを選びます。
3. プロジェクトで新しいセッションを開き、作りたい音を自然文で指示します。

## 変更履歴

- 2026-12-29: 初回登録
