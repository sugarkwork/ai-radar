---
name: "motlab"
genre: "video-gen"
url: "https://github.com/staryone/motlab"
repo: "staryone/motlab"
license: "Apache-2.0"
stars: 817
language: "JavaScript"
created: "2026-11-16"
updated: "2026-12-13"
forks: 87
open_issues: 0
commits_30d: 76
commit_cadence: "daily"
commits_90d: 100
size_kb: 4708
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/RealMarvelX/status/2134592395190636639"]
fetched_at: "2026-12-21T03:11:07.988179+00:00"
---

# motlab

## 出来ること

- 公式READMEによると、motlabは動画シーンをコードで作成・再生・書き出しするエンジンと、シーンを作るエージェントスキルを提供する。素材と短い指示からシーンを作成し、フレーム単位で確認できるビューアで注釈を付け、修正を反映できる。MP4は720p、1080p、1440p、4Kで書き出せ、映像編集向けにアルファ付きProRes 4444も出力できる。これらはREADMEに記載された機能であり、独立した実機検証結果ではない。

## 目的・背景

- READMEでは、各シーンを時刻 t にフレームを描く renderAt(t) 関数を持つcanvasページとして扱い、エージェントが参照素材と指示からシーンを作成し、ビューアでのレビューと修正を経て動画にする仕組みと説明している。

## 依存関係

- README記載の必須要件はNode.js 24以降、Chromium系ブラウザー（Chrome、Chromium、Microsoft EdgeまたはBrave）、PATH上のffmpegとffprobe。Python 3はスキルの補助スクリプト用、Blenderはアセットスキルの主要な3D経路用で、どちらも任意。

## 実行条件

- READMEによるとWindows、macOS、Linuxで動作する。npmでCLIを導入し、setupでエージェント用スキルを設定する手順が記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Node.js 24以降、Chromium系ブラウザー、ffmpegとffprobeを用意する。
2. CLIを導入する: `npm install -g @motlab/cli`
3. Codex向けスキルを設定する: `npx @motlab/cli setup --skill agents`
4. 新しいエージェントセッションを開始する。
5. `motlab new my-video` を実行し、続けて `motlab edit my-video` でサンプルプロジェクトを開く。独自動画では参照素材をフォルダーに置いて、エージェントに motlab を使った動画作成を依頼する。ビューアでフレームに注釈を付け、エージェントに注釈の反映を依頼し、Exportから出力する。

## 変更履歴

- 2026-12-21: 初回登録
