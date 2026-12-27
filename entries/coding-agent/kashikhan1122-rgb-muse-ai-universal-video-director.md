---
name: "Muse AI — Universal Video Director"
genre: "coding-agent"
url: "https://github.com/kashikhan1122-rgb/muse-ai-universal-video-director"
repo: "kashikhan1122-rgb/muse-ai-universal-video-director"
license: "MIT"
stars: 13
language: "Python"
created: "2026-10-31"
updated: "2026-10-31"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 7
size_kb: 56
archived: false
flags: ["unverified"]
risk_notes: "README記載の自動制作機能や品質確認の実用性は独立検証されていない。READMEはMuse AI専用と明記している。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Chenfacai0/status/2137049333648208241"]
fetched_at: "2026-12-27T19:28:51.126201+00:00"
---

# Muse AI — Universal Video Director

## 出来ること

- Muse AI向けに、動画プロンプトから制作工程を進め、完成動画と制作パッケージを出力するSkill。READMEでは、分析、ストーリー、絵コンテ、参照素材、シーン計画、クリップ生成、連続性管理、音声、組み立て、品質確認の工程を挙げている。Muse AIは約10秒単位で生成するため複数クリップを計画してffmpegで組み立て、1メッセージあたり成功した動画生成は最大6回としている。

## 目的・背景

- READMEによると、Muse AIの動画生成上の制約を踏まえて長尺動画を分割制作し、未完の結合を完成品と表示しないこと、失敗した生成や未解決の問題を報告することを目指す。Muse AI専用で、他の動画生成プラットフォーム向けのワークフローは作らない。

## 依存関係

- READMEは補助スクリプトについて「ffmpeg-based」と説明している。その他の依存関係は、提供されたREADME本文では確認できない。

## 実行条件

- Muse AIのワークフロー専用。READMEでは動画を約10秒のクリップとして生成し、ユーザーメッセージごとの成功生成数を最大6回として扱う。長尺制作はユーザーの「continue」による複数メッセージで継続する設計。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Muse AIに、ストーリー、登場人物、場所、長さ、画角、見た目、台詞、ナレーション、カメラ指示など分かる内容を含めた動画プロンプトを送る。不可欠な情報が不足し合理的に推定できない場合は、最小限の確認を行う設計。

## 変更履歴

- 2026-12-27: 初回登録
