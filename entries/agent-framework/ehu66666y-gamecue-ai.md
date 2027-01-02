---
name: "GameCue AI"
genre: "agent-framework"
url: "https://github.com/ehu66666y/gamecue-ai"
flags: ["unverified"]
risk_notes: "README記載の精度・遅延・安全性に関する数値は開発者による合成会話やサンプルでの報告。README自身がv1.0.0の新規ブラインド試験は未実施とし、別シーンでの安全性を確立しないと説明している。実際のゲームや環境での効果は個別に確認が必要。"
repo: "ehu66666y/gamecue-ai"
stars: 178
forks: 1
open_issues: 0
size_kb: 39759
language: "C#"
created: "2026-12-13"
updated: "2026-12-26"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/cutetoxicguy/status/2139270471476523089"]
fetched_at: "2027-01-02T16:08:31.827017+00:00"
---

# GameCue AI

## 出来ること

- プレイヤーの要求から低遅延のオンデバイス行動候補を作り、プレイヤーが話し直し始めたら古い候補を失効させる。オプションでローカルGGUFモデル、プライベートサーバー、互換性のあるホスト型APIによるレビューを利用できる。レビューは既定でオフ。知覚・権限・実行はホストゲーム側が担い、候補確定前に最新の観測を確認する。Godot 4.8向けアドオン、Unity 2022.3とGodotのガイド、.NET・シミュレーター向けの手順をREADMEから参照できる。

## 目的・背景

- プレイヤーの要求や訂正を、ゲーム内キャラクターが実行可能な行動候補に結び付けるためのフレームワーク。見えている物、聞こえた情報、記憶、権限の扱いをホスト側で管理する設計を示す。READMEのRain Shelter例では、プレイヤーには見える傘をキャラクターがブラインドを上げるまで認識できない状況を説明している。

## 依存関係

- READMEではGodot 4.8向けアドオンとUnity 2022.3向けパッケージ・ガイドを案内している。任意のレビュー機能にはローカルGGUFモデル、プライベートサーバー、または互換性のあるホスト型APIを利用できると記載。全機能に共通する必須依存関係はREADMEからは特定できない。

## 実行条件

- README記載の試用版はWindows x64 ZIPを展開してThirdChime.exeを起動する。Godot統合はGodot 4.8、Unity統合はUnity 2022.3を対象として案内されている。物理ハードウェアでは、動作制限と停止を担う独立コントローラーを維持するようREADMEが勧めている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの「Connect a game」からGodot 4.8アドオンまたはUnity 2022.3・Godotガイドへ進み、対象エンジンに統合する。最小例では、アクターと可逆なアクションを一つ用意し、割り込みケースを含めて試す。物体密度、割り込み、可視性ルールは自分の環境で確認する。

## 変更履歴

- 2027-01-02: 初回登録
