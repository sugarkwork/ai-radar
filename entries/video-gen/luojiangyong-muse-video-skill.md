---
name: "Muse Video"
genre: "video-gen"
url: "https://github.com/LuoJiangYong/muse-video-skill"
repo: "LuoJiangYong/muse-video-skill"
license: "MIT"
stars: 149
language: "Python"
created: "2026-06-12"
updated: "2026-09-30"
forks: 29
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 52
size_kb: 38912
archived: false
flags: ["unverified"]
risk_notes: "READMEはプロジェクトを開発中と記載。記載された実測成片や効果は作者の説明であり、独立検証ではない。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/HeLi8866/status/2124472939877961921"]
fetched_at: "2026-11-23T17:22:04.448293+00:00"
---

# Muse Video

> 出典の確認日時: 2026-11-23 17:21 UTC ～ 2026-11-23 17:22 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- READMEによると、動画制作の企画段階で脚本、6/9分割絵コンテ、美術方向、画像・動画プロンプト、字幕仕様、音声生成ブリーフ、下流モデルの呼び出し指示を作成する。六つの役割と8+1段階の制作パイプラインを備え、38事例の技法ライブラリを参照する。動画のレンダリングや合成、AI画像・動画の生成自体は行わず、下流ツールに委ねる。

## 目的・背景

- アイデアを専門的な制作資料へ整理し、下流の動画モデルや制作ツールで使える指示へ編成することを目的とする。READMEはSeedance 2.0への適応を記載し、ComfyUI、HyperFrames、Klingなどの連携先を例示している。

## 依存関係

- READMEはAgent Skills形式で、Skillsに対応するAI Agentでの利用を案内している。実際に利用する下流生成サービスやツールの依存条件は、READMEの記載だけでは特定できない。

## 実行条件

- Skills対応のAI AgentにSkillを導入して利用する。README記載の導入例はGitリポジトリのクローン、またはHermes Skills Hubからのインストール。画像生成機能が使えない場合、Phase 3.5のスタイル確認は省略可能と記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをクローンして利用するAgentのSkillsディレクトリへ配置するか、Hermesでは `hermes skills install muse-video-skill` を実行する。Agentに広告や短編などの動画企画を依頼し、生成された制作資料とモデル呼び出し指示を確認する。READMEではPhase 7の確認を最終確認、Phase 7.5のコンパイルプレビューをモデル呼び出し前の再確認として説明している。

## 変更履歴

- 2026-12-05: 初回登録
