---
name: "Neocortex SDK for Godot"
genre: "agent-framework"
url: "https://github.com/neocortex-link/neocortex-godot-sdk"
repo: "neocortex-link/neocortex-godot-sdk"
license: "Apache-2.0"
stars: 1
language: "GDScript"
created: "2026-11-01"
updated: "2026-11-11"
forks: 1
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 26
size_kb: 6845
archived: false
flags: ["unverified"]
risk_notes: "README記載のバージョンは0.2.0、対応条件はGodot 4.7以降。音声入力にはGodotのAudio Driverで入力を有効化し、利用にはNeocortex APIキーが必要。APIキーはエクスポートしたゲームに含まれるため、READMEは配布可能なキーを使うよう注意している。READMEに対応言語の明記はなく、日本語対応は不明。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/cutetoxicguy/status/2139074181136281984"]
fetched_at: "2027-01-02T08:21:57.630890+00:00"
---

# Neocortex SDK for Godot

## 出来ること

- Godot 4向けのNPC・仮想アシスタントSDK。`NeocortexSmartAgent`はテキスト/音声の入出力、感情付きの応答行、行ごとの音声または応答全体の音声再生、音声ストリーミング、登録アクションの実行に対応するとREADMEに記載。音声入力は音声検出またはpush-to-talkを選べる。ほかに、3Dオブジェクトをエージェントが認識できるインタラクト対象として登録するノード、ARKit形式の口形状ブレンドシェイプを使うリップシンク、チャットUI、最大3キャラクターのグループ会話、クイズ用ノードを含む。グループ会話とクイズにはプラン等の条件がある。

## 目的・背景

- Godot内で会話するNPCや仮想アシスタントを作り、音声入出力やシーン内アクション、周囲のインタラクト対象との連携を組み込むためのSDK。

## 依存関係

- Godot 4.7以降。音声入力を使う場合はProject Settings > Audio > Driver > Enable Inputを有効化する。Neocortex APIキーが必要で、READMEではNeocortexのAPI keysページから取得する手順を案内している。

## 実行条件

- README記載の対象はGodot 4.7以降。プラグインを有効化し、Neocortex dockでAPIキーを保存して利用する。音声入力にはAudio Driverの入力有効化が必要。エクスポートしたゲームにはクライアント側SDKとしてAPIキーが含まれるため、配布可能なキーを使うようREADMEが注意している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 公式GitHubのlatest releaseからSource code (zip)を取得し、`addons/neocortex-godot-sdk`をプロジェクトの`addons`へコピーする。2. Project > Project Settings > PluginsでNeocortexを有効化する。3. Neocortex dockにAPIキーを入力してSaveし、`addons/neocortex-godot-sdk/neocortex_settings.tres`を`.gitignore`へ追加する。4. シーンを開き、Project > Tools > Neocortex > Complete Text ChatまたはComplete Voice Chatを選ぶ。追加されたエージェントを選択し、`character_id`を設定してシーンを実行する。音声入力を使う場合はAudio DriverのEnable Inputも有効にする。

## 変更履歴

- 2027-01-02: 初回登録
