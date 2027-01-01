---
name: "AkiBT"
genre: "agent-framework"
url: "https://github.com/AkiKurisu/AkiBT"
repo: "AkiKurisu/AkiBT"
license: "MIT"
stars: 270
language: "C#"
created: "2022-11-15"
updated: "2025-03-15"
forks: 38
open_issues: 4
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 55640
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/BeyondTheBoxCN/status/2138575908550422727"]
fetched_at: "2027-01-01T09:30:05.928388+00:00"
---

# AkiBT

## 出来ること

- Unity向けにビジュアルノードエディターで行動ツリーを構築し、実行時にノード状態を表示してデバッグできる。共有変数、サブツリー、ノード検索・フィルターに対応し、BehaviorTreeをPrefab、ScriptableObject、JSONとして保存できる。

## 目的・背景

- READMEは、UniBTを基盤に現代的な行動ツリーエディター機能を追加したものと説明している。全フィールドをグラフ上で編集できる設計を特徴として挙げている。

## 依存関係

- Newtonsoft.Json。

## 実行条件

- Unity 2021.3以降。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Release Packageをダウンロードするか、Unity Package Managerで `https://github.com/AkiKurisu/AkiBT.git` を指定して導入する。GameObjectに `AkiBT.BehaviorTreeComponent` を追加し、Open Graph Editorからグラフを開いてノードとパラメーターを設定、ツールバーの保存ボタンで保存する。Unityアプリを実行するとエディターでノード状態を確認できる。

## 変更履歴

- 2027-01-01: 初回登録
