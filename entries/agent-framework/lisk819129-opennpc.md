---
name: "OpenNPC"
genre: "agent-framework"
url: "https://github.com/LISK819129/OpenNPC"
repo: "LISK819129/OpenNPC"
license: "unknown"
stars: 26
language: "C#"
created: "2026-09-13"
updated: "2026-09-21"
forks: 5
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 70511
archived: false
flags: ["unverified"]
risk_notes: "応答速度やペルソナ準拠率はREADMEに記載された作者側の報告で、測定条件や独立検証は確認できない。バックエンドの詳細条件はREADMEからリンクされた別資料にあり、今回の確認対象では未確認。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2131803771365908494"]
fetched_at: "2026-12-27T07:51:17.600785+00:00"
---

# OpenNPC

## 出来ること

- ペルソナJSONに性格、口調、知識、意見などを定義し、会話履歴とともに対話バックエンドへ渡してNPCの返答を生成する。オフラインのMockDialogueProviderもあり、ペルソナの知識や意見などを使った応答ができる。Unityデモ、ブラウザ版、JSON over HTTPの対話契約を含み、READMEではGodotやUnrealなどからも契約を実装できるとしている。

## 目的・背景

- NPCごとの個性や知識をペルソナデータとして扱い、同じ質問でもキャラクターごとに異なる返答を目指すプロジェクト。READMEは、対話バックエンドとペルソナ形式がUnity固有ではないと説明している。モデルによる応答品質や記載された性能値は作者側の説明であり、独立検証は未確認。

## 依存関係

- READMEでは、AIバックエンドにQwen2.5-0.5B-InstructのLoRA微調整モデルとllama.cppを使用すると記載。バックエンドの詳細な依存関係は別のbackend/README.mdに案内されており、今回の確認資料には含まれない。

## 実行条件

- README記載のUnityデモはUnity 6000.6、URP、Input Systemを使用。ブラウザデモはweb/、Windowsプレイヤーはscripts/build-desktop.shから実行する案内がある。AIバックエンドを使わないオフラインモードも記載されている。バックエンドの詳細な実行条件は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ペルソナを追加する場合はframework/examples/personas/にJSONファイルを置き、python scripts/validate_personas.pyで検証し、scripts/generate-assets.shを実行する。READMEにはUnityメニューのOpenNPC → Run Full Pipelineから実行する方法も記載されている。ブラウザデモはweb/から利用する案内がある。

## 変更履歴

- 2026-12-27: 初回登録
