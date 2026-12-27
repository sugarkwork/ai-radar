---
name: "SwiftUI Pro"
genre: "coding-agent"
url: "https://github.com/twostraws/SwiftUI-Agent-Skill"
repo: "twostraws/SwiftUI-Agent-Skill"
license: "MIT"
stars: 6830
language: "unknown"
created: "2026-03-05"
updated: "2026-10-26"
forks: 278
open_issues: 12
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 11
size_kb: 70
archived: false
flags: ["unverified"]
risk_notes: "投稿にある「11個のチェック方向」「既定では確認のみでコードを変更しない」「ルールを必要時に読み込んでトークン消費を抑える」という詳細は、確認したREADMEでは裏付けられない。READMEはiOS 26以降・Swift 6.4以降を対象としている。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/TiagerBao/status/2131920523542306990"]
fetched_at: "2026-12-27T06:28:42.250963+00:00"
---

# SwiftUI Pro

## 出来ること

- SwiftUIのAPI利用、デザイン、パフォーマンス、アクセシビリティ、ナビゲーション、レイアウト、アニメーション、状態管理、VoiceOver、非推奨APIなどについて、AIコーディング支援ツールにガイダンスを提供するAgent Skill。READMEはiOS 26以降とSwift 6.4以降を対象としている。効果や投稿で言及された詳細なチェック動作は独立に確認していない。

## 目的・背景

- 作者は、LLMがSwiftUIで起こしやすい誤りを対象にしたルールをスキルへまとめ、既存のAGENTS.mdに基づく知識をコーディングエージェントで利用できるようにしたと説明している。

## 依存関係

- READMEの導入例はnpxを使用し、npxがない場合はNodeのインストールを案内している。スキル利用時に必要な追加依存関係はREADMEに明記されていない。

## 実行条件

- Claude Code、Codex、Gemini、Cursorなどで利用できるとREADMEに記載。導入例は `npx skills add https://github.com/twostraws/swiftui-agent-skill --skill swiftui-pro`。Claude Code向けのマーケットプレイス導入手順と、リポジトリをcloneして導入する方法も記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ターミナルで `npx skills add https://github.com/twostraws/swiftui-agent-skill --skill swiftui-pro` を実行して導入する。Codexでは `$swiftui-pro`、Claude Codeでは `/swiftui-pro` で呼び出し、自然言語でレビュー対象を指定する方法もREADMEに記載されている。

## 変更履歴

- 2026-12-27: 初回登録
