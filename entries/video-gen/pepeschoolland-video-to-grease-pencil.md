---
name: "Pepe-School-Land Video to Grease Pencil"
genre: "video-gen"
url: "https://github.com/PepeSchoolLand/video-to-grease-pencil"
repo: "PepeSchoolLand/video-to-grease-pencil"
license: "GPL-3.0"
stars: 5
language: "Python"
created: "2026-12-19"
updated: "2026-12-20"
forks: 0
open_issues: 0
commits_30d: 16
commit_cadence: "weekly"
commits_90d: 16
size_kb: 54165
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/nagi_aiwatch/status/2135321324868497522"]
fetched_at: "2026-12-23T01:43:48.795646+00:00"
---

# Pepe-School-Land Video to Grease Pencil

## 出来ること

- 動画、画像シーケンス、静止画を、編集可能なGrease Pencil描画へ変換するBlenderアドオン。線と塗りを別レイヤーにし、点の編集、スカルプト、マテリアル変更による再着色ができるとREADMEは説明している。処理はローカルで行い、AI・アカウント・アップロードは不要とされる。

## 目的・背景

- 2DアニメーションをBlender内で編集できる実ストロークと塗りに変換する用途。READMEは、写真映像、グラデーション、強いテクスチャ、難しいスキャンでは後処理が多くなりうること、色変換で隙間・色むら・粗い縁などが残ることを説明している。各フレームをトレースし、中割りは生成しない。

## 依存関係

- Blenderアドオン。実行時の追加依存関係はREADMEに記載なし。

## 実行条件

- 推奨はBlender 5.3（README上でテストと動画記録に使用）。Blender 4.5 LTS、5.0、5.1、5.2も動作する見込みだが、基本的な自動テストのみ。4.5未満は非対応。Windowsでテスト済み、LinuxとmacOSは未テスト。高詳細設定は長尺・高解像度・複雑な動画で時間がかかる場合がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. GitHub Releasesから `Pepe-School-Land_Video_to_Grease_Pencil_0_5_15_beta.zip` をダウンロードし、解凍しない。2. Blenderの Edit > Preferences > Add-ons > Install from Disk でZIPを選ぶ。緑色の Code > Download ZIP はソースコードであり、アドオンのインストールには使わない。3. Object Modeで動画を3D Viewportへドラッグし、素材に合わせて Lines Only、Fills Only、Lines & Fills を選ぶ。線と色を分けた動画を使う場合は、白背景・同じサイズ・フレームレート・長さにして両方を同時にドラッグすると、線と塗りを分けた描画を作成できるとREADMEに記載されている。

## 変更履歴

- 2026-12-23: 初回登録
