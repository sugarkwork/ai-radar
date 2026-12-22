---
name: "Torque2D"
genre: "other"
url: "https://github.com/TorqueGameEngines/Torque2D"
repo: "TorqueGameEngines/Torque2D"
license: "MIT"
stars: 1771
language: "C"
created: "2020-05-31"
updated: "2026-10-31"
forks: 140
open_issues: 5
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 280314
archived: false
flags: ["unverified"]
risk_notes: "READMEはTorque2D 4.0 Early Access 4について説明しています。記載された機能や手順の実用性・再現性は独立確認していません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/dextune/status/2122638379770949742"]
fetched_at: "2026-12-22T20:46:17.647022+00:00"
---

# Torque2D

## 出来ること

- READMEはTorque2DをC++製の2Dゲームエンジンと説明し、Windows、macOS、Linux、iOS、Android、Webを単一コードベースで対象に挙げています。Box2D物理演算、OpenAL音声、スケルタル／スプライトシートアニメーション、GUIエディター、Asset Managerなどを記載しています。

## 目的・背景

- READMEによると、Torque2D 4.0 Rocket Editionではエディターを追加中で、Early Access 4ではGUI Editorを拡張しています。GUIをキャンバス上で配置・編集し、GUI Profile Editorでテーマを作成できます。

## 依存関係

- Windows向けREADME手順ではVisual Studio 2022と「Desktop development with C++」ワークロード、CMakeが必要です。WebビルドにはEmscripten SDKが必要と記載されています。各プラットフォームの詳細な依存条件はREADMEから確認できません。

## 実行条件

- READMEにはWindows、macOS、Linux、iOS、Android、Web向けのビルド方法が列挙されています。WindowsではVisual Studio 2022用の生成スクリプトを使い、DebugまたはRelease構成でビルドします。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- WindowsでのREADME記載手順：Visual Studio 2022をインストールし、C++デスクトップ開発ワークロードを有効にします。CMakeをインストールしてPATHに追加し、リポジトリのルートで`generate-vs2022.bat`を実行します。生成された`build\vs2022\Torque2D.sln`を開き、DebugまたはReleaseを選んでBuild Solutionを実行します。実行ファイルはリポジトリのルートに出力されるとREADMEに記載されています。

## 変更履歴

- 2026-12-22: 初回登録
