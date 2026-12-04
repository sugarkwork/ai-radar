---
name: "ReelForge"
genre: "video-gen"
url: "https://github.com/gongnyang/reelforge"
repo: "gongnyang/reelforge"
license: "Apache-2.0"
stars: 149
language: "JavaScript"
created: "2026-07-06"
updated: "2026-07-30"
forks: 36
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 54931
archived: false
flags: ["unverified"]
risk_notes: "対応する自然言語、実行時の依存関係・条件の詳細は提示されたREADME本文では確認できない。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/Yarad_ai/status/2126411485404332200"]
fetched_at: "2026-11-28T22:31:30.792541+00:00"
---

# ReelForge

## 出来ること

- READMEによると、短いブリーフからモーショングラフィックス動画を作成するパイプライン。コンセプト、強度曲線とビートグリッド、ギャラリーからの演出選択、コピー配置、方向性チェック、シーン生成、ピークシーンの単独レンダー、全体レンダー、ストリップQCを順に行う。READMEは決定論的レンダーと1fpsでの機械検査・目視審査を説明している。これらの性能や品質は独立検証されていない。

## 目的・背景

- READMEは、空のキャンバスから演出を作る方式ではなく、実レンダー検証済みの振付ギャラリーを使い、ルールと検査ゲートで動画の構成・品質を管理する設計として紹介している。README記載では、ギャラリーの演出は3つのプリセットでレンダー検証され、スタンプを受けたものが利用される。

## 依存関係

- 提示されたREADMEでは、ローカルスモーク手順にnpm ci、hyperframes doctor、Node.jsのCLI実行が記載されている。詳細な依存関係一覧は確認できない。

## 実行条件

- READMEのローカルスモーク手順は、リポジトリ内でnpm ciとhyperframes doctorを実行し、最小3シーンのfixtureを作業ディレクトリへコピーした後、node bin/vf pipeline run <PROJECT_DIR> --profile mock、node bin/vf studio <PROJECT_DIR> --port 4317を実行する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: READMEの提示本文からは、動画生成機能が日本語入力または出力に対応するか確認できない。日本語READMEへのリンクがあることだけでは機能の対応を判断できない。（出典: https://github.com/gongnyang/reelforge）

## 最短手順

- README推奨のエージェント経路は、Claude Codeでリポジトリを開き、skills/reelforge/SKILL.mdを登録して動画作成を依頼する方法。ローカルスモークは依存関係を導入し、fixtureを用意してmockプロファイルでパイプラインを実行する。

## 変更履歴

- 2026-12-04: 初回登録
