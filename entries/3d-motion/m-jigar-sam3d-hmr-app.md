---
name: "SAM3D Human Mesh Recovery Desktop App"
genre: "3d-motion"
url: "https://github.com/M-Jigar/SAM3D-HMR-App"
repo: "M-Jigar/SAM3D-HMR-App"
license: "unknown"
language: "unknown"
created: "2026-12-05"
updated: "2026-12-19"
forks: 2
open_issues: 0
commits_30d: 19
commit_cadence: "weekly"
commits_90d: 19
size_kb: 43175
archived: false
flags: ["low-quality", "unverified"]
risk_notes: "READMEのUnsigned Executable Noteで、アプリの実行のためWindows Smart App Controlをオフにするよう推奨しています。 READMEは未署名EXEの実行を妨げるWindows Smart App Controlを無効化するよう勧めています。セキュリティ機能の無効化を推奨する記述があるため注意してください。速度や精度は独立検証されていません。 GitHub APIでライセンスを確認できていません。"
stars: 12
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/VFXDESK/status/2135267029854949425"]
fetched_at: "2026-12-23T23:48:33.695147+00:00"
---

# SAM3D Human Mesh Recovery Desktop App

## 出来ること

- 公式READMEによると、MetaのSAM3D Bodyを基にしたWindowsデスクトップアプリで、画像からポーズ付きの人体メッシュを作成します。リグ・メッシュ・キャリブレーション済みカメラをGLB、Blender、Cinema 4D向けに出力でき、Daz Studio 6のGenesis 8／8.1／9フィギュアへポーズを転送できます。作者は、Dazでの手足の交差や一部ポーズでの足の精度に限界があると記載しています。これらはREADME上の説明で、独立した動作・精度検証ではありません。

## 目的・背景

- 作者は、MetaのSAM3D Bodyを3Dアーティストが使いやすいよう、依存関係のセットアップと各種出力を簡単にする目的でアプリ化したと説明しています。背景人物やコンセプト作業での利用例も作者の提案です。

## 依存関係

- READMEでは、Auto SetupがAIモデルとPyTorchをダウンロードし、依存関係をセットアップすると説明されています。PythonやNode.jsの個別インストールは不要とされています。ディスク容量はアプリ約1 GBに加え、依存関係用に約10 GBが目安です。

## 実行条件

- README記載の条件はWindows 10／11 64-bit、NVIDIA GPU（約8 GB VRAM、最近のドライバー）、インターネット接続（初回セットアップと起動時の更新確認用）です。AMD GPUはCUDA非対応のため対象外とされています。DCC連携はBlender 4.2 LTS以降、Cinema 4D 2023以降、Daz Studio 6とGenesis 8／8.1／9に対応し、Daz Studio 4.xは対象外です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：1) 製品ページから最新版インストーラーをダウンロードする。2) インストーラーを実行する。3) Auto Setup用に約10 GBの空きがあるフォルダーを選ぶ。セットアップがAIモデルとPyTorchをダウンロードする。4) スタートメニューまたはEXEからSAM3D-HMRを起動する。READMEはEXEが未署名で、Windowsの保護機能により実行を止められる場合があるとも記載し、Smart App Controlを無効化することを勧めています。

## 変更履歴

- 2026-12-23: 初回登録
