---
name: "Inhabitant: long-horizon human-scene interaction"
genre: "3d-motion"
url: "https://ryenhails.github.io/Inhabitant/"
published: "2026-11-18"
flags: ["unverified"]
risk_notes: "74/75タスク完了などの数値は著者によるInhabitベンチマーク上の報告で、各タスク1回の実行。一般の制作環境やBlenderでの効果・再現性は確認されていない。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2123899193794179216"]
fetched_at: "2026-12-26T05:02:47.707251+00:00"
---

# Inhabitant: long-horizon human-scene interaction

## テーマ

- 自然言語の家事タスクから、複数区間にわたる全身の人間・シーン相互作用動作を生成するInhabitant研究フレームワーク。

## 著者の主張

- 著者は、LLMエージェントが事前学習済み動作生成器に位置・経路・姿勢などの空間制御を与え、シミュレーターで実行結果を測定し、必要に応じて修正・再試行して区間を確定すると説明している。プロジェクトページでは、Inhabitの75タスク・31レイアウトでClaude Opus 5.5を使い74タスクを完了したと報告。

## 裏取り・注意点

- プロジェクトページとarXiv論文で、学習を追加せず、事前学習済み動作生成器とシーンシミュレーターを接続する構成、および試行・測定・修正の流れを確認。論文の提出日は2026-11-18。ベンチマーク数値は著者の評価結果で、各タスク1回の実行と記載されている。Blenderでの利用や一般制作への再現性は資料から確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 公式プロジェクトページ: https://ryenhails.github.io/Inhabitant/
arXiv論文・公開日: https://arxiv.org/abs/2611.25005

## 変更履歴

- 2026-12-26: 初回登録
