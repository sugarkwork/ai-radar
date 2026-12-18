---
name: "Box3D for Unity"
genre: "other"
url: "https://github.com/Suvitruf/box3d-unity"
repo: "Suvitruf/box3d-unity"
license: "MIT"
language: "C#"
flags: ["unverified"]
risk_notes: "READMEはearly (0.8.x) とし、エンジンがv0.1でAPI安定性の保証がなく、更新時に破壊的変更がありうると説明している。README記載の性能比較は独立に検証していない。"
stars: 290
forks: 18
open_issues: 1
size_kb: 13768
created: "2026-07-03"
updated: "2026-11-21"
archived: false
commits_30d: 3
commits_90d: 16
commit_cadence: "monthly"
type: "repo"
added: "2026-12-18"
first_seen: "2026-12-18"
sources: ["https://x.com/dextune/status/2121936260595929092"]
fetched_at: "2026-12-18T21:12:32.700742+00:00"
---

# Box3D for Unity

## 出来ること

- READMEによると、Box3DのネイティブC APIをUnity向けC#レイヤーから利用でき、剛体・形状・ジョイント、接触やセンサーのイベント、レイ／形状キャスト、重なり判定、独立したAABB空間インデックス、キネマティックカプセルのキャラクタームーバーを扱える。記録したシミュレーションの再生・フレーム単位のスクラブ・発散検出、GPU粒子水なども機能として挙げられている。これらはREADMEの説明であり、ここで独立検証したものではない。

## 目的・背景

- READMEは、本プロジェクトをBox3D物理エンジンの薄いUnityラッパーと説明し、Box3DおよびJoltPhysicsUnityから受けた設計上の影響を記載している。エンジンとラッパーは初期段階で、更新に伴う破壊的変更の可能性がある。

## 依存関係

- README記載では、Unity向けにBox3Dのネイティブバイナリを同梱。サンプルシーンはURPを想定し、インタラクティブなサンプルにはInput Systemパッケージが必要。

## 実行条件

- README記載の要件はUnity 6000.0以降。ネイティブバイナリの同梱対象はWindows x64、Linux x64、Android arm64、WebGL。macOS/iOS向けビルドスクリプトはあるが、バイナリはまだ同梱されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの推奨方法はOpenUPM CLIで `openupm add com.suvitruf.box3d` を実行すること。手動の場合はUnityのEdit → Project Settings → Package Manager → Scoped RegistriesでNameに `package.openupm.com`、URLに `https://package.openupm.com`、Scope(s)に `com.suvitruf` を追加し、Window → Package Manager → My Registriesからインストールする。Git URLを使う場合はPackage ManagerのAdd package from git URLに `https://github.com/Suvitruf/box3d-unity.git` を指定する。READMEには `World.Create(WorldDef.Default)` でWorldを作成し、BodyとShapeを作成、`world.Step(Time.fixedDeltaTime)` でステップし、最後に `world.Destroy()` するC#例も掲載されている。

## 変更履歴

- 2026-12-18: 初回登録
