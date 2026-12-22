---
name: "Kazusa"
genre: "agent-framework"
url: "https://github.com/f1yingbanana/kazusa"
flags: ["unverified"]
risk_notes: "早期開発段階で、READMEは不具合や破壊的変更の可能性を明記。ベンチマーク結果は作者の報告であり、独立検証は未実施。"
repo: "f1yingbanana/kazusa"
stars: 143
forks: 15
open_issues: 8
size_kb: 99084
language: "TypeScript"
created: "2026-10-23"
updated: "2026-12-22"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ai_hakase_/status/2135181293386170598"]
fetched_at: "2026-12-22T14:03:23.428644+00:00"
---

# Kazusa

## 出来ること

- 複数のキャラクターが記憶、目標、予定を持ち、移動や会話を行う世界を構築する。観察や任意のキャラクターとしての参加、地図編集、グループチャット、Discord連携が可能とREADMEに記載。管理役のARONAに世界や人物の作成を依頼できる。

## 目的・背景

- キャラクターごとの設定と記憶を維持する対話世界を目指す。作者は直近の会話と過去の会話・人物Wikiからの検索を組み合わせる構成を説明している。評価結果は作者による報告。

## 依存関係

- ソース実行にはGitとNode.js 24.16以降または26.1以降が必要。モデル接続先としてOpenRouter、OpenRP、Ollama、LM Studio、OpenAI互換サーバーなどが挙げられている。音声は任意で、Irodoriを使うspeech.cppまたはElevenLabsのキーを設定する。

## 実行条件

- Mac・Windows向けインストーラーまたはソース実行を案内。モデル提供元を設定する必要があり、ローカルモデルも選択可能。世界データは apps/kazusa/world/ に保存される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: Irodori TTS v5を利用した日本語音声の説明あり。作者による記述。（出典: https://github.com/f1yingbanana/kazusa）

## 最短手順

- ReleasesからMac・Windows向けインストーラーを取得するか、GitとNode.jsを用意して次を実行する。

```bash
git clone https://github.com/f1yingbanana/kazusa.git && cd kazusa && npm run dev
```

セットアップ画面で世界、活動するキャラクター、操作する人物、モデル提供元を選択する。音声を使う場合はSettings > Modelsで提供元を追加し、Voiceで選択する。

## 変更履歴

- 2026-12-22: 初回登録
