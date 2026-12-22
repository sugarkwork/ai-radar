---
name: "HeyGen Skills"
genre: "video-gen"
url: "https://github.com/heygen-com/skills"
flags: ["unverified"]
risk_notes: "動画生成品質、翻訳精度、口型同期の効果は独立検証していない。投稿が述べる他の4ツールとの一貫した連携は、このREADMEでは確認できない。"
repo: "heygen-com/skills"
stars: 615
forks: 99
open_issues: 9
size_kb: 1173
language: "Shell"
created: "2026-01-22"
updated: "2026-12-08"
archived: false
license: "MIT"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Manorgw/status/2134818886855934046"]
fetched_at: "2026-12-21T14:12:23.329856+00:00"
---

# HeyGen Skills

## 出来ること

- HeyGenのアバター作成、動画生成、動画翻訳・吹き替え用の3スキルを提供する。READMEによると、アバター情報をAVATAR-<NAME>.mdに保存し、動画生成時に再利用できる。

## 目的・背景

- コーディングエージェントから画像や説明を使ってアバター動画を制作し、既存動画を翻訳するためのスキル集。

## 依存関係

- HeyGen CLIとAPIキー、またはOAuth対応のリモートMCP接続を利用する。READMEではCLIのAPI利用は別途課金、MCPは既存のHeyGenプランのクレジットを消費すると説明している。

## 実行条件

- gh skill installにはGitHub CLI v2.90以降が必要。CLIのワンライナーはmacOS/Linux向け。HEYGEN_API_KEY設定時はCLIを優先し、未設定でMCPが利用可能ならMCPを使用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- gh skill install heygen-com/skills heygen-avatar、同様にheygen-videoとheygen-translateを導入する。READMEの手順でCLIを導入し、HEYGEN_API_KEYを設定してheygen auth statusで確認する。写真を指定してheygen-avatarを使い、続いてheygen-videoに30〜60秒の自己紹介動画を依頼する。

## 変更履歴

- 2026-12-22: 初回登録
