---
name: "OBVPM Director"
genre: "video-gen"
url: "https://github.com/Jinx138/obvpm-h3-director"
repo: "Jinx138/obvpm-h3-director"
license: "GPL-3.0"
stars: 21
language: "Python"
created: "2026-11-08"
updated: "2026-12-22"
forks: 7
open_issues: 0
commits_30d: 11
commit_cadence: "weekly"
commits_90d: 27
size_kb: 4874
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿文はMITライセンスと記す一方、取得済みリポジトリ情報のlicenseはGPL-3.0。README本文にライセンス表記がなく、READMEからは不一致を確定できない。 投稿文はMITライセンスと述べているが、取得済みリポジトリ情報はGPL-3.0。README本文にはライセンス条項の記載がなく、投稿とリポジトリ情報の食い違いをREADMEでは確定できない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/mapte_fireball/status/2123916375551029291"]
fetched_at: "2026-12-26T06:12:47.227892+00:00"
---

# OBVPM Director

## 出来ること

- ComfyUI上でMiniMax H3 Ref2VA向けのプロンプト作成を支援する。自然言語の指示や画像参照から、キャラクターの同一性、動き、演技、カメラ、雰囲気、台詞、連続性を考慮した構造化プロンプトを作り、ユーザーが確認・編集できる。READMEでは、OBVPMタイムラインの音声メタデータとユーザー指示を文脈として扱える一方、音声を聴いたり文字起こししたりはしないと説明している。生成結果や音声の品質はH3側による。

## 目的・背景

- シーンの意味や演出意図をプロンプトにまとめる作業を支援し、最終プロンプトの制御をユーザーに残す。タイムライン編集、conditioning、レンダリング、takes、Recipes、Seed HuntはOBVPM側が担当する。

## 依存関係

- READMEによると、ComfyUIにカスタムノードとして導入する。LLM推論用バックエンドはllama.cpp、Ollama、OpenAI互換APIのワークスペースがあり、llama.cpp/OllamaではComfyUI-llama-multimodalを利用する構成が案内されている。llama.cppでは利用者がGGUFモデルとAnalyst用の対応vision projector（mmproj）を用意する。OBVPMワークスペースではOBVPM、OBVPM Timeline、KJNodesの連携が必要。モデル重みは同梱されない。

## 実行条件

- README記載の導入手順は、ComfyUI Manager/Registry経由、またはリポジトリをComfyUI/custom_nodesへcloneする方法。配置後にComfyUIを再起動し、ブラウザーをハードリロードする。必要なモデルIDや接続を設定するまで、ワークスペースの状態表示はModel not configuredとなる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. サンプルJSONワークスペースをComfyUIで開く。2. Context Prepareへ画像参照やRefModsを接続し、実行して参照内容を確認・編集した後、再実行してreference mapを更新する。3. 自然言語でシーンの動作や意図を入力し、台詞は正確な文言を引用する。4. DIRECTを押してAnalyst、Composer、Validatorを実行する。5. 結果を確認し、Shot EditorのAPPLYでプロンプトをRecipeへ渡して生成経路に接続する。

## 変更履歴

- 2026-12-26: 初回登録
