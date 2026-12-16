---
name: "ACE-Step 1.5"
genre: "tts-audio"
url: "https://github.com/ACE-Music/ACE-Step-1.5"
repo: "ACE-Music/ACE-Step-1.5"
license: "MIT"
stars: 16096
language: "Python"
created: "2025-09-04"
updated: "2026-12-14"
forks: 2145
open_issues: 180
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 14273
archived: false
flags: ["unverified"]
risk_notes: "READMEでは50以上の言語の歌詞に対応すると説明しているが、日本語が対応言語に含まれるかは記載から確認できない。性能・品質に関する数値や比較もREADME上のプロジェクト説明であり、独立した実測としては確認していない。"
type: "repo"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/iHamadFahad7/status/2120485385654403333"]
fetched_at: "2026-12-16T14:54:58.219285+00:00"
---

# ACE-Step 1.5

## 出来ること

- READMEによると、ACE-Step 1.5は音楽生成モデルで、プロンプトや歌詞を用いた楽曲生成、参照音声に基づくスタイル指定、カバー生成、部分編集、ステム分離、ボーカルからの伴奏生成、BPM・調・拍子などの制御に対応する。歌詞は50以上の言語に対応するとREADMEに記載されている。これらはプロジェクトの説明であり、独立した性能・品質評価ではない。

## 目的・背景

- READMEは、短いループから最長10分の楽曲まで扱うオープンソースの音楽生成モデルとして紹介している。LMが楽曲の設計情報や歌詞・キャプションを生成し、DiTが音声を生成する構成と説明している。

## 依存関係

- READMEのQuick Startではuvをインストールし、リポジトリを取得してuv syncを実行する手順が示されている。Python 3.11〜3.12が必要。モデルは初回起動時に自動ダウンロードされると記載されている。

## 実行条件

- READMEではCUDA GPUを推奨し、MPS、ROCm、Intel XPU、CPUも対応対象としている。VRAM量に応じたDiT・LMモデルの選択表も掲載されている。ROCmをWindowsで使う場合はPython 3.12が必要との注記がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：uvをインストールし、`git clone https://github.com/ACE-Step/ACE-Step-1.5.git`、`cd ACE-Step-1.5`、`uv sync`を実行する。Gradio UIは`uv run acestep`、REST APIサーバーは`uv run acestep-api`で起動する。初回起動時にモデルが自動ダウンロードされるとREADMEに記載されている。

## 変更履歴

- 2026-12-16: 初回登録
