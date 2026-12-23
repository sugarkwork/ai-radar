---
name: "ComfyUI-RetroGamesBuilder"
genre: "other"
url: "https://github.com/GeekatplayStudio/ComfyUI-RetroGamesBuilder"
repo: "GeekatplayStudio/ComfyUI-RetroGamesBuilder"
stars: 37
forks: 5
open_issues: 0
size_kb: 9195
language: "Python"
created: "2026-12-10"
updated: "2026-12-11"
archived: false
license: "MIT"
commits_30d: 15
commits_90d: 15
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/dextune/status/2133879955339788315"]
fetched_at: "2026-12-23T12:32:02.586559+00:00"
---

# ComfyUI-RetroGamesBuilder

## 出来ること

- 作者によると、ComfyUIの6段階のノードでプロンプトからブラウザーゲームを生成する。プラットフォーマー、横視点ダンジョン、縦スクロールシューティング、見下ろし型ダンジョンに対応。物語、キャラクター、背景、レベル、任意の音楽を生成し、HTMLとZIPを出力する。ヘッドレスブラウザーでのレベル検証と修復も作者が説明している。

## 目的・背景

- ローカルLLMによる企画、Flux.2 Kleinによる画像生成、ACE-Step 1.5による音楽生成をComfyUIで連携させる。READMEではクラウドサービスを使用しない構成としている。

## 依存関係

- ComfyUI、ローカルLLMサーバー（既定はOllamaのgemma3:12b）、Flux.2 Klein 4B用モデル一式。音楽用ACE-Step 1.5モデルは任意。レベルテストにはNode.js 22以上とChrome、EdgeまたはChromiumが必要。READMEによれば追加Pythonパッケージは不要。

## 実行条件

- LLMは /v1/chat/completions エンドポイントを提供し、ループバックアドレスのみ許可される。モデル名や接続先はconfig.jsonで設定する。ブラウザーの指定にはRETRO_BROWSERを使用できる。生成中にモデルはダウンロードされない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. ComfyUI/custom_nodesで git clone https://github.com/GeekatplayStudio/ComfyUI-RetroGamesBuilder.git を実行し、ComfyUIを再起動する。
2. READMEの指定先に画像モデルを配置し、ローカルLLMを準備する。音楽を使う場合は音楽モデルも配置する。
3. Node.js 22以上と対応ブラウザーを用意する。
4. workflows/ の single_prompt.json を開き、最初のノードにプロンプトを入力してキューに追加する。
5. ComfyUI/output/retro_games/<game title>/game/index.html を開く。

## 変更履歴

- 2026-12-23: 初回登録
