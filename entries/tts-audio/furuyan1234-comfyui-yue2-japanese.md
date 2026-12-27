---
name: "ComfyUI-YuE2-Japanese"
genre: "tts-audio"
url: "https://github.com/FURUYAN1234/ComfyUI-YuE2-Japanese"
repo: "FURUYAN1234/ComfyUI-YuE2-Japanese"
license: "Apache-2.0"
stars: 0
language: "Python"
created: "2026-09-13"
updated: "2026-12-25"
forks: 0
open_issues: 0
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 13
size_kb: 12070
archived: false
flags: ["unverified"]
risk_notes: "入力された投稿抜粋は漫画制作エコシステムの案内で、このリポジトリREADMEが説明する日本語作曲ワークフローとは内容が一致しません。登録内容は指定されたリポジトリのREADMEに基づきます。YuE2-3BおよびYuE2-Vaeの重みはCC BY-NC 4.0とREADMEに記載されています。モデル条件はソフトウェアのApache-2.0ライセンスと別です。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/FURUYAN123456/status/2132267674663281104"]
fetched_at: "2026-12-27T00:32:02.146710+00:00"
---

# ComfyUI-YuE2-Japanese

## 出来ること

- 日本語で希望を入力し、LM Studioで日本語の歌詞と曲調を作成してから、YuE2で歌と伴奏を生成するComfyUIワークフロー。READMEでは、生成した音源をMiniMax H3 MVワークフローへ渡す連携例も案内しています。

## 目的・背景

- Windows上のLM Studioと、WSL内のComfyUIおよび独立したYuE2環境を組み合わせる日本語作曲向けパッケージです。

## 依存関係

- README記載の構成要素はLM Studio、ComfyUI、WSL内のYuE2環境、およびYuE2-3B向けモデルです。YuE2-3BとYuE2-Vaeの重みにはCC BY-NC 4.0が適用されるとREADMEに記載されています。

## 実行条件

- READMEはWindows上のLM StudioとWSL内のComfyUI・YuE2環境を使うローカル構成を案内しています。必要なモデルと環境の詳細はREADMEの導入手順を参照してください。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 日本語の希望入力と日本語の歌詞生成に対応するとREADMEが説明している。曲調の生成言語など、これ以外の言語対応範囲はREADMEの確認できた記述からは不明。（出典: https://github.com/FURUYAN1234/ComfyUI-YuE2-Japanese）

## 最短手順

- 配布ZIPを展開し、READMEの導入手順とモデル要件に従って環境を用意します。初回はZIP一式を導入し、環境構築後は単独配布のワークフローJSONを読み込めます。日本語で希望を入力し、LM Studioによる歌詞・曲調の作成とYuE2による歌・伴奏生成を行います。

## 変更履歴

- 2026-12-27: 初回登録
