---
name: "OpenMontage"
genre: "video-gen"
url: "https://github.com/viganr/openmontage"
repo: "viganr/openmontage"
license: "AGPL-3.0"
stars: 6
language: "unknown"
created: "2026-04-15"
updated: "2026-04-13"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 23279
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 確認対象のURLは viganr/openmontage だが、添付READMEのclone手順は calesthio/OpenMontage を指定している。対象URLとREADME記載の配布元・版の関係は確定できない。 セットアップ手順と記載機能の実用性・再現性は未確認。添付READMEのclone先は calesthio/OpenMontage で、対象URLの viganr/openmontage と異なるため、配布元と対象版の関係は要確認。"
type: "repo"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/AKhomssi/status/2132710745959989609"]
fetched_at: "2026-12-16T01:36:25.528917+00:00"
---

# OpenMontage

## 出来ること

- READMEでは、AIコーディングアシスタントを用いて、調査、台本作成、素材生成、編集、最終構成までを扱う動画制作システムと説明されている。実映像素材を使う経路と、画像を使う動画制作の双方を記載している。これはREADMEの説明であり、機能・効果は独立検証していない。

## 目的・背景

- READMEは、自然言語で希望を伝え、AIコーディングアシスタントを動画制作に利用する方法を紹介している。対応するアシスタントとしてClaude Code、Cursor、Copilot、Windsurf、Codexを挙げている。

## 依存関係

- README記載の前提条件はPython 3.10以上、FFmpeg、Node.js 18以上、ファイルを読みコードを実行できるAIコーディングアシスタント。手動セットアップ例ではrequirements.txt、remotion-composerのnpm依存関係、piper-ttsをインストールする。

## 実行条件

- READMEはmacOS向けにbrew、Linux向けにaptを使ったFFmpeg導入例を掲載し、Windowsではnpm installがERR_INVALID_ARG_TYPEで失敗する場合に npx --yes npm install を使うよう案内している。利用にはPython、Node.js、FFmpegとAIコーディングアシスタントが必要とされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順：1) `git clone https://github.com/calesthio/OpenMontage.git` 2) `cd OpenMontage` 3) `make setup` 4) プロジェクトをAIコーディングアシスタントで開き、作りたい動画を自然言語で指示する。READMEにはmakeがない場合の手動インストール例もある。対象URLとREADMEのclone先が異なるため、対象版でこの手順が使えるかは未確認。

## 変更履歴

- 2026-12-16: 初回登録
