---
name: "Summit Trail — Unity AI Agentで作成したデモプロジェクト"
genre: "coding-agent"
url: "https://github.com/yuxel/unity-ai-agent-demo"
repo: "yuxel/unity-ai-agent-demo"
license: "unknown"
language: "C#"
flags: ["unverified"]
risk_notes: "リポジトリのライセンスはAPI上でunknown。READMEでは第三者アセットの利用条件としてStandard Unity Asset Store EULAに言及しているが、リポジトリ自体のライセンスは確認できない。READMEの制作時間やエージェントの動作に関する記述は作者の説明で、独立検証はしていない。 GitHub APIでライセンスを確認できていません。"
stars: 1
forks: 0
open_issues: 0
size_kb: 115086
created: "2026-12-12"
updated: "2026-12-12"
archived: false
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/nagi_aiwatch/status/2132056881354903724"]
fetched_at: "2026-12-27T01:29:40.569515+00:00"
---

# Summit Trail — Unity AI Agentで作成したデモプロジェクト

## 出来ること

- READMEによると、Unity AI Agentにプロンプトを入力して、地形・登山道・木・三人称操作キャラクター・旗・環境音・音楽・キー表示を含むシーンを作成したデモ。プロンプト9件と、完成したシーンを開いて操作する手順が掲載されている。エージェントがコードを書き、アセットを取り込み・生成し、プレイテストして各手順をコミットしたという説明もあるが、これは作者の記述で未検証。

## 目的・背景

- 作者がUnity AI Agentを使って約40分で作成したと説明する、夕暮れの登山道シーンのプロジェクト例。作業ログは `AIAgent/Memory.md`、会話ログは `AIAgent/Chats/` にあるとREADMEに記載。

## 依存関係

- READMEでは、Unity AI Agentは `Packages/manifest.json` 経由でGitHubから導入されると説明。シーンを開く前にUnity Asset Storeから「European Forests – Realistic Trees」と「Starter Assets: Character Controllers | URP」を取得・インポートする必要がある。これらはリポジトリに含まれず、READMEは配布条件を理由に同梱していないと説明している。Conifers [BOTD] は任意で、シーンでは未使用。

## 実行条件

- README記載の対象環境はUnity 6000.7.0f1（Unity 6.7）。指定されたAsset Storeパッケージをインポート後、`Assets/Scenes/main.unity` を開いてPlayを押す。プレイにはAPIキー不要。エージェントを使って制作を続けるには、UnityのAI Agent設定に自身のキーを登録するとREADMEにある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Unity 6000.7.0f1でプロジェクトを開く。
2. Asset Storeから「European Forests – Realistic Trees」と「Starter Assets: Character Controllers | URP」を取得し、Package Managerからダウンロード・インポートする。
3. `Assets/Scenes/main.unity` を開いてPlayを押す。WASDで移動、Shiftで走る、Spaceでジャンプ、マウスで視点操作、F1でキー表示を切り替える。

## 変更履歴

- 2026-12-27: 初回登録
