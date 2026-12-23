---
name: "NVIDIA Blast SDK"
genre: "3d-motion"
url: "https://github.com/NVIDIAGameWorks/Blast"
flags: ["unverified"]
risk_notes: "投稿にある破片の接続グラフ管理と分離物体の識別の詳細は添付READMEでは確認できない。ライセンス条件も不明。 GitHub APIでライセンスを確認できていません。"
repo: "NVIDIAGameWorks/Blast"
stars: 468
forks: 89
open_issues: 0
size_kb: 390363
language: "C++"
created: "2017-02-06"
updated: "2026-09-29"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 7
commit_cadence: "monthly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/Maxdkhye/status/2133958318255415760"]
fetched_at: "2026-12-23T11:10:12.013291+00:00"
---

# NVIDIA Blast SDK

## 出来ること

- Blast SDKと単体テストをビルドできる。PhysX拡張とWindows用SampleAssetViewerは任意で追加できる。

## 目的・背景

- 投稿ではゲームの動的破壊と破壊可能な3Dアセットの制作を研究するための候補として紹介されている。

## 依存関係

- WindowsではVisual Studio 2019のC++デスクトップ開発ワークロードとWindows 10または11 SDKが必要。LinuxではネイティブC++ツールチェーンが必要。Packman管理の依存物は公開CloudFront配布元から取得する。PhysX拡張には展開済みPhysX SDKが必要。

## 実行条件

- 既定ビルドはSDKと単体テストを含む。PhysX拡張にはinclude/PxPhysicsAPI.hとdebugまたはreleaseのバイナリディレクトリが必要。旧版でPxSharedが別配布の場合はinclude/foundation/PxTransform.hを含むルートも指定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Windowsでは `repo.bat build -r`、Linuxでは `./repo.sh build -r` を実行する。出力先は `_build/<platform>/release/blast-sdk`。デバッグのみなら `-d` を使う。Windowsでビューアーも生成する場合は `repo.bat build -r --samples --physx-path C:\path\to\physx` を実行し、`_build\windows-x86_64\release\blast-sdk\bin` から `SampleAssetViewer.exe` を起動する。

## 変更履歴

- 2026-12-23: 初回登録
