---
name: "Emotica"
genre: "image-gen"
url: "https://github.com/deepratna-awale/Emotica"
repo: "deepratna-awale/Emotica"
license: "MIT"
stars: 100
language: "Python"
created: "2023-12-29"
updated: "2026-12-25"
forks: 8
open_issues: 1
commits_30d: 8
commit_cadence: "weekly"
commits_90d: 96
size_kb: 21727
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された機能・効果は作者の説明であり、独立した実機検証ではない。再現性や実用性は未確認。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2124352170497626354"]
fetched_at: "2026-12-26T18:49:09.481557+00:00"
---

# Emotica

## 出来ること

- キャラクター画像から28種類の表情を描き直し、ポーズ、衣装、背景、画風を維持する表情スプライトを作成する。AUTOMATIC1111、Forge、reForge、SD.Nextの拡張、ComfyUI／SwarmUIのカスタムノード、InvokeAIノード、各環境のAPIを使うスタンドアロンアプリ、SillyTavern拡張を用意。顔のインペイントとComfyUI上のQwen-Image-Editによる指示編集に対応し、写真にも使えるとREADMEに記載。アニメーションスプライトや、SillyTavern向けLive2DモデルとCubism Editorでリギングするためのレイヤー付きPSDも生成できると説明している。

## 目的・背景

- SillyTavernのキャラクターカードやビジュアルノベル向けに、1枚のキャラクター画像から表情差分を作るツール。

## 依存関係

- 利用する導入先により異なる。READMEではAUTOMATIC1111／Forge／reForge／SD.NextにADetailer、ComfyUI／SwarmUIにImpact PackとSubpackが必要と記載。SillyTavern拡張はスタンドアロンアプリの稼働が必要。

## 実行条件

- README記載のPython条件は3.10以上。対応先はAUTOMATIC1111、Forge、reForge、SD.Next、ComfyUI／SwarmUI、InvokeAI。スタンドアロンアプリは各環境のAPIを利用し、ローカルまたはリモートGPUで動作させる構成。Fooocusは拡張システムがないため非対応と記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 利用中の画像生成環境に合わせて導入する。AUTOMATIC1111／Forge／reForge／SD.NextではExtensions → AvailableからEmoticaを検索して導入し、ADetailerを追加する。ComfyUI／SwarmUIではComfyUI Managerまたは`comfy node install emotica`を使い、Impact PackとSubpackを追加する。InvokeAIはNodes → Git Repository URLにこのリポジトリURLを指定する。スタンドアロン版はGitHub ReleasesのzipまたはREADME記載のDockerコマンドで起動できる。

## 変更履歴

- 2026-12-26: 初回登録
