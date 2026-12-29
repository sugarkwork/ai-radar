---
name: "Omni-H3-AV"
genre: "video-gen"
url: "https://github.com/RedRoman/Omni-H3-AV"
repo: "RedRoman/Omni-H3-AV"
license: "MIT"
stars: 13
language: "Python"
created: "2026-12-06"
updated: "2026-12-08"
forks: 2
open_issues: 1
commits_30d: 14
commit_cadence: "weekly"
commits_90d: 14
size_kb: 183561
archived: false
flags: ["unverified"]
risk_notes: "READMEの技術説明・ベンチマーク値は作者による記載で、独立検証は未実施。READMEにはMIT Licenseとあるが、モデル重みの利用条件は別途確認できていない。"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/Machinedelusion/status/2130425436991570411"]
fetched_at: "2026-12-29T01:19:14.473871+00:00"
---

# Omni-H3-AV

## 出来ること

- READMEによると、動画の映像と音声をまとめて復元するリポジトリ。視覚経路で白バランスや文字・細部を扱い、音声経路で音声復元と音楽の保護を行う構成を説明している。長尺動画向けのPhaseLockストリーミング機構、CPUで実行できるチャンク計画・音楽ガード・safetensors検証のCLI例も掲載。性能値はREADME内の作者報告で、独立検証は未実施。

## 目的・背景

- READMEは、現代の複合劣化映像での文字のぼけや色味のずれ、古い映画でのチャンク境界の色変化や音声処理による音楽の消失を課題として挙げ、映像と音声を分離した経路と長尺向け条件付けを採用したと説明している。

## 依存関係

- READMEはOpen-H3を基盤モデルとして挙げ、Python 3.10以上を示している。個別の依存パッケージ一覧は添付README本文にない。

## 実行条件

- READMEに記載の条件はPython 3.10以上。インストール例はリポジトリをcloneして `pip install -e .`。チャンク計画、音楽ガード、safetensors検証にはCPU向けCLI例がある。長尺動画の復元に必要なGPUやVRAMなどの実行条件はREADME本文では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順例: `git clone https://github.com/RedRoman/Omni-H3-AV.git`、`cd Omni-H3-AV`、`pip install -e .`。CPU CLI例は `omni-h3-av plan-phaselock --frames 1440 --cuts 336,672,960,1200`、`omni-h3-av music-guard --input degraded_violin.wav --output restored_violin.wav`、`omni-h3-av verify-safetensors --weights-dir weights/`。

## 変更履歴

- 2026-12-29: 初回登録
